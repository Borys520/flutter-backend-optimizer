# Firebase & Firestore Optimization Reference

## Table of Contents
1. Firestore Read Optimization
2. Firestore Write Optimization
3. Firestore Data Bundles
4. Cloud Functions Performance
5. Firebase Auth Optimization
6. Firebase Storage & CDN
7. Cost Reduction Strategies
8. Security Rules Performance
9. Firebase Console Profiling Guide
10. Anti-Pattern Checklist

---

## 1. Firestore Read Optimization

### Query Efficiency
- **Use composite indexes** for multi-field queries — missing indexes cause full collection scans. Check Firebase Console → Firestore → Indexes for missing index warnings.
- **Always paginate** with `.limit()` + `startAfterDocument()` — never load entire collections
- **Use field masks** via `.select()` to fetch only needed fields — reduces bandwidth and read cost
- **Prefer `where` over client-side filtering** — every document returned is a read you pay for
- **Cache query results** with `Source.cache` for repeat reads within a session
- **Use `count()` and `sum()` aggregation queries** instead of fetching documents just to count them — aggregation queries cost 1 read per up to 1000 index entries, vs 1 read per document

### Snapshot Listeners
- Use `snapshots()` listeners sparingly — each active listener counts as reads on every change
- Prefer one-time `.get()` for data that doesn't need real-time updates
- When using listeners, scope them tightly (specific document > filtered collection > full collection)
- Always cancel stream subscriptions in `dispose()` — leaked listeners = leaked reads + memory
- Use `includeMetadataChanges: false` (the default) unless you need to distinguish cache vs server
- Consider **listener multiplexing** — one listener on a filtered collection is cheaper than many document listeners

### Offline Persistence
```dart
// Enable with appropriate cache size
FirebaseFirestore.instance.settings = const Settings(
  persistenceEnabled: true,
  cacheSizeBytes: Settings.CACHE_SIZE_UNLIMITED, // or a specific limit like 100MB
);
```
- Offline cache serves reads without network calls — reduces both latency and costs
- Set `cacheSizeBytes` based on your data size — unlimited is fine for most apps, but monitor disk usage on low-storage devices
- Use `Source.cache` explicitly when you know data is fresh enough
- Call `doc.get(const GetOptions(source: Source.cache))` to try cache first
- **Cache-first pattern**: Try cache, fall back to server, update cache in background

### Document Structure
- **Denormalize** frequently-read data to avoid extra reads (e.g., store user name on post document)
- Use **subcollections** for 1:many relationships instead of arrays (arrays can't be queried efficiently)
- Keep documents under **1MB** — split large data into subcollections
- Use **maps** for small, bounded sets; **subcollections** for unbounded or queryable sets
- **Flatten nested maps** for queries — Firestore can't efficiently query deeply nested structures
- Consider **collection group queries** for querying across subcollections of the same name

---

## 2. Firestore Write Optimization

### Batched Writes
```dart
final batch = FirebaseFirestore.instance.batch();
for (final item in items) {
  batch.set(collectionRef.doc(item.id), item.toJson());
}
await batch.commit(); // Single network round-trip for up to 500 operations
```
- Batch writes are atomic and count as a single network request
- Maximum **500 operations** per batch — split larger sets into multiple batches
- Use `batch.set()` with `SetOptions(merge: true)` to avoid overwriting entire documents
- Batches reduce network round-trips but NOT write costs (each operation is still billed)

### Transactions
- Use transactions only when you need read-then-write consistency
- Keep transactions fast — they retry on contention (up to 5 times by default), so slow transactions cause cascading retries
- Never perform side effects (API calls, UI updates) inside transactions
- **Limit reads inside transactions** — each read in a transaction holds a lock
- For simple increments, prefer `FieldValue.increment()` over transactions — no contention

### Write Debouncing
```dart
// Debounce auto-save: write once after user stops typing for 2 seconds
Timer? _debounceTimer;

void onFormChanged(Map<String, dynamic> data) {
  _debounceTimer?.cancel();
  _debounceTimer = Timer(const Duration(seconds: 2), () {
    _saveToFirestore(data);
  });
}
```
- Debounce user input before writing (e.g., search-as-you-type saving to Firestore)
- Aggregate rapid changes client-side and write once (e.g., form auto-save every 2-3 seconds, not every keystroke)
- Use `FieldValue.serverTimestamp()` for server-canonical timestamps instead of client `DateTime.now()`

---

## 3. Firestore Data Bundles

### What Are Data Bundles
Data Bundles are pre-packaged Firestore query results that can be served from a CDN or your own backend. They let you serve Firestore data without incurring per-read costs for each client.

### When to Use
- **Common/shared data** — content that many users read but rarely changes (product catalogs, configuration, FAQs)
- **Initial app data** — bootstrap the app with cached data before Firestore is even initialized
- **Cost reduction** — serve thousands of clients from one CDN-cached bundle instead of thousands of individual Firestore reads

### Implementation Pattern
```javascript
// Cloud Function that builds and serves a bundle
const { getFirestore } = require('firebase-admin/firestore');

exports.createBundle = functions.https.onRequest(async (req, res) => {
  const db = getFirestore();
  const bundle = db.bundle('latest-products');

  const productsQuery = db.collection('products')
    .where('active', '==', true)
    .orderBy('updatedAt', 'desc')
    .limit(100);

  const bundleBuffer = await bundle
    .add('active-products', productsQuery)
    .build();

  // Set CDN cache headers — serve from edge for 1 hour
  res.set('Cache-Control', 'public, max-age=3600, s-maxage=3600');
  res.end(bundleBuffer);
});
```

```dart
// Flutter client loads the bundle
import 'package:cloud_firestore/cloud_firestore.dart';
import 'package:http/http.dart' as http;

Future<void> loadProductBundle() async {
  final response = await http.get(Uri.parse('https://your-cdn.com/bundles/products'));
  final bundle = FirebaseFirestore.instance.loadBundle(response.bodyBytes);

  // Wait for bundle to load into local cache
  await bundle.last;

  // Now query from cache — zero Firestore reads
  final snapshot = await FirebaseFirestore.instance
      .collection('products')
      .where('active', isEqualTo: true)
      .get(const GetOptions(source: Source.cache));
}
```

### Cost Impact
- Building the bundle: **1 read per document** (server-side, one-time)
- Serving the bundle: **$0** in Firestore reads (CDN/HTTP cost only)
- 10,000 users reading 100 products = **100 reads** (build) vs **1,000,000 reads** (without bundles)

---

## 4. Cloud Functions Performance

### Cold Start Reduction
- **Minimize dependencies** — every import adds to cold start time. Lazy-import heavy packages.
- **Use 2nd gen functions** — they have better cold start performance and concurrency support
- **Set `minInstances: 1`** for critical functions to keep at least one instance warm
- **Prefer smaller, focused functions** over large monolithic ones
- **Use global initialization** — initialize clients (Firestore, Storage) outside the function handler so they're reused across invocations

### Execution Optimization
- **Use regional deployment** — deploy functions in the same region as your Firestore database
- **Set appropriate memory/CPU** — under-provisioned functions run slower. Profile and adjust.
- **Return early** — send response to client ASAP, then continue background work with `res.end()` before async operations
- **Use `onCall` for authenticated requests** — saves you from manually verifying auth tokens
- **Use concurrency settings** (2nd gen) — process multiple requests per instance instead of one-at-a-time

### Cost Control
- Set `maxInstances` to cap scaling and prevent runaway costs
- Use `timeoutSeconds` to kill stuck functions (default 60s is often too generous)
- Prefer Firestore triggers over scheduled functions when reacting to data changes
- Move heavy computation to client-side when possible (user's device is free compute)
- **Monitor invocation counts** — Firebase Console → Functions → Dashboard shows invocations per function
- Use `functions.logger` instead of `console.log` — structured logs are cheaper to query

---

## 5. Firebase Auth Optimization

- **Cache auth state** — use `FirebaseAuth.instance.authStateChanges()` stream, don't re-check on every screen
- **Use `idTokenChanges()`** instead of `authStateChanges()` when you need token refresh awareness
- **Persist auth** — Firebase handles this by default, but verify it's not being overridden
- **Token refresh** — ID tokens expire after 1 hour. Use `getIdToken(true)` only when you get a 401, not preemptively
- **Minimize custom claims** — they're included in every token payload. Keep them under 1000 bytes total.
- **Use Auth emulator** in development to avoid hitting production Auth quotas
- **Batch custom claims updates** — each `setCustomUserClaims()` call triggers a token refresh for the user

---

## 6. Firebase Storage & CDN

- **Use Firebase Storage download URLs with caching** — URLs are CDN-backed with configurable `Cache-Control`
- **Set Cache-Control headers** on upload:
  ```dart
  final metadata = SettableMetadata(
    cacheControl: 'public, max-age=604800', // 7 days
    contentType: 'image/webp',
  );
  await ref.putFile(file, metadata);
  ```
- **Use thumbnails** — generate resized images via Cloud Function or Firebase Extensions (`Resize Images`), don't serve full-res to mobile
- **Compress before upload** — use `flutter_image_compress` or similar before uploading user images. Target 80% quality for JPEG, use WebP when possible.
- **Use resumable uploads** for files >5MB to handle network interruptions
- **Delete unused files** — implement cleanup Cloud Functions for orphaned files (e.g., when a user deletes a post but the image remains)
- **Use Storage security rules** to prevent unauthorized uploads and limit file sizes

---

## 7. Cost Reduction Strategies

### Read Cost
- Implement client-side caching layer (Hive, drift, shared_preferences) to avoid repeat Firestore reads
- Use `get()` with cache source for non-critical data
- Aggregate data server-side (Cloud Function that pre-computes stats) instead of reading + computing client-side
- Review security rules — overly complex rules with `get()` calls increase both latency and cost
- **Use Data Bundles** for shared/common data (see Section 3)
- **Use aggregation queries** (`count()`, `sum()`, `average()`) instead of fetching all documents to compute on client

### Write Cost
- Batch related writes (up to 500 per batch)
- Debounce/throttle writes from user input
- Use `merge: true` instead of full document overwrites
- Consider if you really need Firestore — analytics events should go to Analytics, not Firestore
- **Use `FieldValue.increment()`** for counters instead of read-then-write

### Function Cost
- Avoid infinite loops (Function writes to Firestore → triggers another Function)
- Use `change.before` and `change.after` to skip no-op triggers
- Set `minInstances` only for truly critical paths
- **Set `maxInstances`** to prevent bill shock during traffic spikes
- **Use 2nd gen concurrency** — fewer instances processing more requests = lower cost

### Cost Estimation Quick Math
```
Firestore pricing (approximate, check current pricing):
- Reads:  ~$0.036 per 100,000 reads
- Writes: ~$0.108 per 100,000 writes
- Deletes: ~$0.012 per 100,000 deletes
- Storage: ~$0.108 per GB/month

Quick estimate for an app:
- 10,000 DAU × 50 reads/session × 30 days = 15M reads/month ≈ $5.40
- 10,000 DAU × 10 writes/session × 30 days = 3M writes/month ≈ $3.24
- With caching optimization (reduce reads by 60%): 6M reads ≈ $2.16 (saved $3.24/month)
```

### Monitoring
- **Set up Firebase budget alerts** — Billing → Budgets & Alerts
- **Use Firebase console Usage tab** to identify expensive queries — Firestore → Usage
- **Enable Firestore query profiling** in debug mode
- **Set up daily cost reports** — export billing data to BigQuery for trend analysis
- **Track reads per screen** — add custom logging to identify which screens cost the most

---

## 8. Security Rules Performance

- **Keep rules simple** — complex rules with multiple `get()` calls add latency and cost reads
- **Limit `get()` calls in rules** — each `get()` in a security rule is a billed read. Maximum 10 per request.
- **Use custom claims** for role-based access instead of reading a users collection in rules
- **Avoid recursive rules** — they can't be optimized and may timeout
- **Cache rule evaluations** — Firestore caches rule results for identical requests for a short time
- **Test rules with the emulator** — Firestore Emulator shows rule evaluation time and which `get()` calls fire
- **Use `request.auth.token`** fields instead of additional `get()` calls where possible

---

## 9. Firebase Console Profiling Guide

### Where to Look

| What to check | Where in Console | What to look for |
|---|---|---|
| Read/write volume | Firestore → Usage | Spikes, unexpected growth, reads >> writes |
| Expensive queries | Firestore → Indexes | Missing index warnings (yellow banner) |
| Collection sizes | Firestore → Data | Collections with unexpectedly many documents |
| Function performance | Functions → Dashboard | Cold start %, execution time p50/p99, error rate |
| Function logs | Functions → Logs | Errors, timeouts, slow execution warnings |
| Auth usage | Authentication → Usage | Sign-in attempts, failed auth, unusual patterns |
| Storage bandwidth | Storage → Usage | Download bandwidth (CDN cost), upload volume |
| Monthly cost | Billing → Reports | Filter by service to see what costs the most |
| Budget alerts | Billing → Budgets | Set alerts at 50%, 80%, 100% of expected spend |

### Profiling Workflow
1. **Start with the bill** — identify which Firebase service costs the most
2. **Drill into usage** — check the Usage tab for that service to see volume trends
3. **Correlate with code** — search codebase for calls to that service, identify hot paths
4. **Measure per-screen** — add temporary logging to count reads/writes per screen transition
5. **Optimize the top offender** — fix the single most expensive pattern first
6. **Re-measure** — wait 24-48 hours and compare costs

---

## 10. Anti-Pattern Checklist

Scan the codebase for these common Firebase anti-patterns:

**Reads:**
- [ ] Reading entire collections without `.limit()` or `.where()`
- [ ] Using `snapshots()` listener when a one-time `get()` would suffice
- [ ] Not cancelling Firestore stream subscriptions in `dispose()`
- [ ] Fetching user profile from Firestore on every screen instead of caching it
- [ ] Using multiple document listeners when a single collection query would work
- [ ] Not using aggregation queries (`count()`) when only a count is needed
- [ ] Loading all documents to filter client-side instead of using server queries

**Writes:**
- [ ] Writing to Firestore on every keystroke without debouncing
- [ ] Using read-then-write for simple counters instead of `FieldValue.increment()`
- [ ] Storing large blobs (images, files) directly in Firestore documents
- [ ] Full document overwrites when `merge: true` or `update()` would suffice

**Cloud Functions:**
- [ ] Cloud Functions importing heavy packages they don't fully use
- [ ] Missing composite indexes causing slow queries (check Firebase console warnings)
- [ ] Firestore trigger functions that can re-trigger themselves (infinite loop)
- [ ] Not using 2nd gen functions for new development
- [ ] No `maxInstances` cap on production functions

**General:**
- [ ] Not using offline persistence when the app should work offline
- [ ] Missing Firebase App Check for production
- [ ] Not using Data Bundles for commonly-read shared data
- [ ] No budget alerts configured in Firebase Console
