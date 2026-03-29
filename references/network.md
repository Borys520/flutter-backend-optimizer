# API & Network Layer Optimization Reference

## Table of Contents
1. HTTP Client Configuration
2. Request Optimization
3. Caching Strategies
4. Error Handling & Retry Logic
5. Connectivity & Offline Support
6. Serialization Performance
7. GraphQL Optimization
8. WebSocket & Real-Time Optimization
9. API Monitoring & Observability
10. Anti-Pattern Checklist

---

## 1. HTTP Client Configuration

### Dio Setup (Recommended)
```dart
final dio = Dio(BaseOptions(
  connectTimeout: const Duration(seconds: 10),
  receiveTimeout: const Duration(seconds: 15),
  sendTimeout: const Duration(seconds: 10),
  headers: {
    'Accept': 'application/json',
    'Accept-Encoding': 'gzip, deflate, br',  // Enable compression (br = brotli)
  },
));

// Add interceptors in order — order matters!
dio.interceptors.addAll([
  AuthInterceptor(),        // 1. Token refresh (must be first to attach headers)
  CacheInterceptor(),       // 2. Response caching (short-circuits network if cache hit)
  RetryInterceptor(),       // 3. Retry on failure (wraps the actual request)
  if (kDebugMode) LogInterceptor(responseBody: true),  // 4. Logging (debug only!)
]);
```

### Connection Management
- **Reuse HTTP connections** — Dio and http package do this by default, but verify with `persistentConnection: true`
- **Set appropriate timeouts** — 10s connect, 15s receive is a good baseline for mobile. Adjust per endpoint if needed (file uploads need longer).
- **Enable compression** — `Accept-Encoding: gzip, deflate, br` reduces payload size by 60-80% typically. Brotli (`br`) is ~15-20% better than gzip when supported.
- **Use HTTP/2** when server supports it — multiplexing eliminates head-of-line blocking. Use `dio_http2_adapter` for HTTP/2 with Dio.
- **Set `maxConnectionsPerHost`** — default is unlimited, which can overwhelm servers. 6-8 is reasonable for mobile.

---

## 2. Request Optimization

### Request Deduplication
```dart
class ApiClient {
  final Map<String, Future<Response>> _pendingRequests = {};

  Future<Response> get(String url) {
    // Return existing future if same request is already in-flight
    return _pendingRequests.putIfAbsent(url, () async {
      try {
        return await _dio.get(url);
      } finally {
        _pendingRequests.remove(url);
      }
    });
  }
}
```
- Prevent duplicate simultaneous requests for the same resource
- Critical for list screens where multiple widgets may request the same data
- Key should include URL + relevant query params + user context

### Request Batching
```dart
// Batch multiple IDs into a single request
class BatchedLoader<T> {
  final _pendingIds = <String>{};
  Timer? _batchTimer;
  final Map<String, Completer<T>> _completers = {};

  Future<T> load(String id) {
    final completer = Completer<T>();
    _completers[id] = completer;
    _pendingIds.add(id);

    // Batch requests within a 50ms window
    _batchTimer?.cancel();
    _batchTimer = Timer(const Duration(milliseconds: 50), _executeBatch);

    return completer.future;
  }

  Future<void> _executeBatch() async {
    final ids = Set<String>.from(_pendingIds);
    _pendingIds.clear();
    final results = await api.getMany(ids); // Single batch API call
    for (final entry in results.entries) {
      _completers.remove(entry.key)?.complete(entry.value);
    }
  }
}
```
- Combine multiple small requests into a single batch endpoint when available
- Use GraphQL to fetch related data in one request instead of multiple REST calls
- Implement a request queue that batches writes and sends them together
- **DataLoader pattern** (above) — collect IDs within a time window, fetch all at once

### Pagination
- **Cursor-based pagination** preferred over offset-based (more efficient, no skipping, stable under inserts)
- **Infinite scroll** — load next page when user is 3-5 items from bottom, not at the very end
- **Page size** — 20-30 items is a good default for mobile; too small = too many requests, too large = slow initial render
- **Prefetch next page** in background after current page renders
- **Cache pages independently** — don't re-fetch page 1 when loading page 3

### Payload Reduction
- Request only needed fields (use `fields` query param or GraphQL field selection)
- Use efficient date formats (ISO 8601 or Unix timestamps, not verbose strings)
- Compress request bodies for large uploads (`gzip` the body, set `Content-Encoding: gzip`)
- Use **ETags / If-Modified-Since** for conditional requests — server returns 304 (no body) if unchanged
- **Avoid Base64 encoding binary data in JSON** — use multipart upload instead (Base64 adds ~33% overhead)

---

## 3. Caching Strategies

### Multi-Layer Cache Architecture
```
Request → Memory Cache (LRU) → Disk Cache (HTTP) → Network
                ↑                      ↑                ↓
                └──────────────────────┴───────── Store Response
```

### Memory Cache (Session-Scoped)
```dart
class LruMemoryCache<K, V> {
  final int maxSize;
  final _cache = LinkedHashMap<K, V>();

  LruMemoryCache({this.maxSize = 100});

  V? get(K key) {
    final value = _cache.remove(key);
    if (value != null) _cache[key] = value; // Move to end (most recent)
    return value;
  }

  void put(K key, V value) {
    _cache.remove(key);
    _cache[key] = value;
    while (_cache.length > maxSize) {
      _cache.remove(_cache.keys.first); // Evict oldest
    }
  }

  void invalidate(K key) => _cache.remove(key);
  void clear() => _cache.clear();
}
```
- Set max size to prevent memory bloat (e.g., 100 entries or 10MB)
- Clear on logout or when app goes to background for extended period
- Use for hot data: current user profile, active screen data, config

### Disk Cache (Persistent)
- **dio_cache_interceptor** for HTTP response caching with full cache-control support
- **Hive** or **drift** for structured data caching with custom TTLs
- Respect `Cache-Control` headers from server when using HTTP caching
- Set max cache age appropriate to data freshness needs:
  - User profile: 5-15 minutes
  - Static content (categories, config): 1-24 hours
  - Images: 7-30 days
  - API responses: use server's Cache-Control, or default 5 min
- Implement **cache invalidation on writes** — if you update a resource, invalidate its cache entry

### Stale-While-Revalidate Pattern
```dart
Future<Data> getData(String key) async {
  // 1. Return cached data immediately (fast path)
  final cached = await _cache.get(key);
  if (cached != null && !cached.isExpired) {
    return cached.data;
  }

  // 2. If stale but exists, return stale and revalidate in background
  if (cached != null) {
    unawaited(_revalidateInBackground(key));
    return cached.data;
  }

  // 3. No cache — fetch from network (slow path)
  return _fetchAndCache(key);
}
```
- Best UX pattern — user sees data instantly, gets fresh data on next access
- Use for data that changes but isn't critically real-time (feeds, profiles, lists)
- Track cache age so you can distinguish "fresh" from "stale but usable" from "too old to show"

### Cache Invalidation Strategies
- **Time-based (TTL)** — simple expiration per cache entry. Good default.
- **Event-based** — invalidate when user performs a write action (e.g., edit profile → invalidate profile cache)
- **Version-based** — server returns ETag or version number, client compares before using cache
- **Push-based** — server notifies via WebSocket, push notification, or Server-Sent Events
- **Write-through** — update cache immediately on write, then sync to server
- **Write-behind** — queue writes, update cache optimistically, flush to server in background

---

## 4. Error Handling & Retry Logic

### Retry with Exponential Backoff + Jitter
```dart
Future<Response> retryRequest(
  Future<Response> Function() request, {
  int maxRetries = 3,
  Duration initialDelay = const Duration(seconds: 1),
}) async {
  for (int attempt = 0; attempt <= maxRetries; attempt++) {
    try {
      return await request();
    } on DioException catch (e) {
      if (attempt == maxRetries || !_isRetryable(e)) rethrow;

      // Exponential backoff with jitter to avoid thundering herd
      final baseDelay = initialDelay * pow(2, attempt);
      final jitter = Duration(milliseconds: Random().nextInt(1000));
      await Future.delayed(baseDelay + jitter);
    }
  }
  throw StateError('Unreachable');
}

bool _isRetryable(DioException e) {
  if (e.type == DioExceptionType.connectionTimeout ||
      e.type == DioExceptionType.receiveTimeout ||
      e.type == DioExceptionType.connectionError) {
    return true;
  }
  final status = e.response?.statusCode ?? 0;
  return status == 429 || status >= 500;
}
```

### What to Retry
- **Retry:** Timeouts, connection errors, 500/502/503/504, 429 (with backoff)
- **Don't retry:** 400/401/403/404/409/422 — these are client errors that won't change on retry
- **Special handling:** 429 (rate limit) — retry after `Retry-After` header value, not your own backoff
- **Idempotency:** Only auto-retry GET/HEAD/OPTIONS. Retry POST/PUT/DELETE only if the API is idempotent or you use idempotency keys.

### Typed Error Handling
```dart
sealed class ApiError {
  const ApiError();
}

class NetworkError extends ApiError {
  final String message;
  const NetworkError(this.message);
}

class AuthError extends ApiError {
  const AuthError();
}

class ValidationError extends ApiError {
  final Map<String, List<String>> fieldErrors;
  const ValidationError(this.fieldErrors);
}

class ServerError extends ApiError {
  final int statusCode;
  final String? message;
  const ServerError(this.statusCode, [this.message]);
}

class RateLimitError extends ApiError {
  final Duration retryAfter;
  const RateLimitError(this.retryAfter);
}
```
- Parse error responses into typed exceptions — don't try to deserialize error bodies as success models
- Log errors with context (request URL, method, status code, duration) for debugging
- Use Dart 3 sealed classes for exhaustive error handling in the UI layer

---

## 5. Connectivity & Offline Support

### Connectivity Monitoring
```dart
// Use connectivity_plus for network state
final subscription = Connectivity().onConnectivityChanged.listen((results) {
  if (results.contains(ConnectivityResult.none)) {
    _switchToOfflineMode();
  } else {
    _syncPendingChanges();
  }
});

// IMPORTANT: connectivity_plus only detects network interface state,
// NOT actual internet reachability. For reachability:
Future<bool> hasInternet() async {
  try {
    final result = await InternetAddress.lookup('example.com')
        .timeout(const Duration(seconds: 3));
    return result.isNotEmpty && result[0].rawAddress.isNotEmpty;
  } catch (_) {
    return false;
  }
}
```

### Offline-First Architecture
```
Write Path:
  User action → Write to local DB → Update UI → Queue for sync → Sync when online

Read Path:
  UI request → Local DB (instant) → Background: fetch from server → Update local DB → Notify UI
```
- **Read path:** Local DB → Network (with background revalidation)
- **Write path:** Write to local queue → Sync when online → Confirm or handle conflict
- Use drift (SQLite) or Hive for local persistence
- Implement **conflict resolution** strategy upfront:
  - **Last-write-wins** — simplest, may lose data
  - **Server-wins** — safe, may discard user changes
  - **Merge** — complex, best UX, requires domain-specific logic
  - **Prompt user** — show conflict and let them choose

### Request Queue for Offline Writes
```dart
class OfflineQueue {
  final Database _db;

  Future<void> enqueue(QueuedRequest request) async {
    await _db.insert('offline_queue', {
      'id': const Uuid().v4(),
      'method': request.method,
      'url': request.url,
      'body': jsonEncode(request.body),
      'headers': jsonEncode(request.headers),
      'created_at': DateTime.now().toIso8601String(),
      'retry_count': 0,
    });
  }

  Future<void> processQueue() async {
    final pending = await _db.query('offline_queue', orderBy: 'created_at ASC');
    for (final item in pending) {
      try {
        await _sendRequest(item);
        await _db.delete('offline_queue', where: 'id = ?', whereArgs: [item['id']]);
      } catch (e) {
        await _incrementRetryCount(item['id']);
        if (item['retry_count'] >= 5) await _moveToDeadLetter(item);
        break; // Stop processing — maintain order
      }
    }
  }
}
```
- Queue failed writes with full request data (method, URL, body, headers)
- Process queue FIFO when connectivity returns
- Handle stale writes (if queued for too long, discard or confirm with user)
- Deduplicate queued requests to the same resource
- **Dead letter queue** — after N failures, move to a dead letter table and alert the user

---

## 6. Serialization Performance

### Code Generation (Required for Production)
```yaml
# pubspec.yaml — always use latest versions, check docs-and-packages.md
dependencies:
  json_annotation: # latest
  freezed_annotation: # latest

dev_dependencies:
  json_serializable: # latest
  freezed: # latest
  build_runner: # latest
```
- **Always use json_serializable or freezed** — runtime reflection (`dart:mirrors`) is slow, increases app size, and prevents tree shaking
- Code-gen serialization is **5-10x faster** than manual `Map` parsing
- freezed gives you immutability + `copyWith` + equality + sealed unions for free

### Dart 3 Patterns for Data Models
```dart
// Sealed class for API responses — exhaustive pattern matching
sealed class ApiResult<T> {
  const ApiResult();
}

class Success<T> extends ApiResult<T> {
  final T data;
  const Success(this.data);
}

class Failure<T> extends ApiResult<T> {
  final ApiError error;
  const Failure(this.error);
}

// Usage with pattern matching — compiler enforces exhaustiveness
Widget build(BuildContext context) {
  return switch (result) {
    Success(:final data) => DataWidget(data: data),
    Failure(:final error) => ErrorWidget(error: error),
  };
}
```

```dart
// Records for lightweight data transfer (no class needed)
Future<({List<Product> items, int totalCount, String? nextCursor})> fetchProducts() async {
  final response = await dio.get('/products');
  return (
    items: (response.data['items'] as List).map(Product.fromJson).toList(),
    totalCount: response.data['totalCount'] as int,
    nextCursor: response.data['nextCursor'] as String?,
  );
}
```

### Optimization Tips
- Use `@JsonKey(includeFromJson: false)` for computed fields — skip unnecessary parsing
- Prefer `int` and `double` over `String` for numeric data — faster to parse
- Use `DateTime.parse()` sparingly — parse dates only when displayed, store as ISO string or Unix timestamp
- For large lists (100+ items), **parse in an isolate** to avoid jank:
  ```dart
  final items = await Isolate.run(() {
    final list = jsonDecode(jsonString) as List;
    return list.map((e) => Item.fromJson(e as Map<String, dynamic>)).toList();
  });
  ```
- **Use `@JsonSerializable(createToJson: false)`** if you only deserialize (saves code-gen output size)

---

## 7. GraphQL Optimization

### Query Optimization
- **Request only needed fields** — GraphQL's biggest advantage; over-fetching is a design smell
- **Use fragments** for shared field sets across queries:
  ```graphql
  fragment UserBasic on User {
    id
    name
    avatarUrl
  }

  query GetPost($id: ID!) {
    post(id: $id) {
      title
      body
      author { ...UserBasic }
      comments { author { ...UserBasic } }
    }
  }
  ```
- **Avoid deeply nested queries** — each nesting level may trigger additional DB queries server-side (N+1 problem)
- **Use `@defer` and `@stream`** if supported — progressive data loading for better perceived performance

### Persisted Queries & APQ
```dart
// Automatic Persisted Queries (APQ) — send hash instead of full query text
// Reduces request payload size significantly for complex queries
final client = GraphQLClient(
  link: HttpLink(
    'https://api.example.com/graphql',
    useGETForQueries: true, // Enables CDN caching for queries
  ),
  cache: GraphQLCache(store: HiveStore()),
);
```
- **Persisted queries** — register queries server-side, send only a query ID. Eliminates query parsing cost and reduces payload.
- **APQ (Automatic Persisted Queries)** — first request sends hash + query; server caches it; subsequent requests send only the hash
- **GET for queries** — enables CDN/HTTP caching of query results (only for queries, not mutations)

### Normalized Cache
```dart
// graphql_flutter normalized cache — automatic cache updates on mutations
final cache = GraphQLCache(
  store: HiveStore(),
  typePolicies: {
    'User': TypePolicy(
      keyFields: {'id': true}, // Cache key = User:<id>
    ),
    'Post': TypePolicy(
      keyFields: {'id': true},
      fields: {
        'comments': FieldPolicy(merge: (existing, incoming) => incoming), // Replace strategy
      },
    ),
  },
);
```
- Use normalized cache (`graphql_flutter` or `ferry`) for automatic cache updates across queries
- Configure `fetchPolicy` per query:
  - `cacheFirst` — for rarely changing data (config, categories)
  - `cacheAndNetwork` — for stale-while-revalidate pattern (feeds, lists)
  - `networkOnly` — for real-time critical data (payments, auth state)
  - `cacheOnly` — for offline-first screens
- **Optimistic updates** — update cache immediately on mutation, rollback on error:
  ```dart
  mutate(MutationOptions(
    document: gql(updatePostMutation),
    optimisticResult: {'updatePost': {'id': postId, 'title': newTitle}},
  ));
  ```

### Subscription Management
- Use WebSocket subscriptions only for truly real-time features (chat, live scores, collaborative editing)
- Unsubscribe when screen is not visible (`dispose()` or lifecycle-aware management)
- Implement reconnection logic with exponential backoff
- **Fallback to polling** when subscriptions aren't critical — simpler and more reliable:
  ```dart
  // Poll every 30 seconds instead of maintaining a WebSocket
  final result = useQuery(QueryOptions(
    document: gql(query),
    pollInterval: const Duration(seconds: 30),
  ));
  ```

---

## 8. WebSocket & Real-Time Optimization

### When to Use WebSockets vs Polling vs SSE
| Pattern | Use when | Overhead |
|---------|----------|----------|
| **WebSocket** | Bidirectional real-time (chat, collab editing, gaming) | High (persistent connection) |
| **Server-Sent Events (SSE)** | Server-to-client streaming (notifications, feeds) | Medium (one-way connection) |
| **Long polling** | Simple real-time, WebSocket not available | Medium (repeated requests) |
| **Short polling** | Low-frequency updates (every 30s+) | Low (periodic requests) |

### WebSocket Best Practices
```dart
class WebSocketManager {
  WebSocketChannel? _channel;
  Timer? _heartbeat;
  int _reconnectAttempt = 0;
  static const _maxReconnectDelay = Duration(minutes: 2);

  void connect(String url) {
    _channel = WebSocketChannel.connect(Uri.parse(url));
    _reconnectAttempt = 0;
    _startHeartbeat();

    _channel!.stream.listen(
      _onMessage,
      onError: (_) => _reconnect(url),
      onDone: () => _reconnect(url),
    );
  }

  void _startHeartbeat() {
    _heartbeat?.cancel();
    _heartbeat = Timer.periodic(const Duration(seconds: 30), (_) {
      _channel?.sink.add(jsonEncode({'type': 'ping'}));
    });
  }

  void _reconnect(String url) {
    _heartbeat?.cancel();
    final delay = Duration(
      seconds: min(pow(2, _reconnectAttempt).toInt(), _maxReconnectDelay.inSeconds),
    );
    _reconnectAttempt++;
    Future.delayed(delay, () => connect(url));
  }

  void dispose() {
    _heartbeat?.cancel();
    _channel?.sink.close();
  }
}
```
- **Heartbeat/ping** — keep connection alive, detect dead connections early
- **Reconnect with backoff** — exponential backoff with a max delay cap
- **Batch outgoing messages** — don't send one WebSocket message per keystroke
- **Compress messages** — use `permessage-deflate` extension if supported
- **Disconnect when backgrounded** — reconnect when app resumes to save battery

---

## 9. API Monitoring & Observability

### Client-Side API Metrics
```dart
class MetricsInterceptor extends Interceptor {
  @override
  void onRequest(RequestOptions options, RequestInterceptorHandler handler) {
    options.extra['startTime'] = DateTime.now().millisecondsSinceEpoch;
    handler.next(options);
  }

  @override
  void onResponse(Response response, ResponseInterceptorHandler handler) {
    final startTime = response.requestOptions.extra['startTime'] as int;
    final duration = DateTime.now().millisecondsSinceEpoch - startTime;

    _reportMetric(ApiMetric(
      url: response.requestOptions.path,
      method: response.requestOptions.method,
      statusCode: response.statusCode ?? 0,
      durationMs: duration,
      responseSize: response.data.toString().length,
      fromCache: response.extra['fromCache'] == true,
    ));

    handler.next(response);
  }

  @override
  void onError(DioException err, ErrorInterceptorHandler handler) {
    final startTime = err.requestOptions.extra['startTime'] as int?;
    final duration = startTime != null
        ? DateTime.now().millisecondsSinceEpoch - startTime
        : 0;

    _reportMetric(ApiMetric(
      url: err.requestOptions.path,
      method: err.requestOptions.method,
      statusCode: err.response?.statusCode ?? 0,
      durationMs: duration,
      isError: true,
      errorType: err.type.name,
    ));

    handler.next(err);
  }
}
```

### What to Track
- **Latency** — p50, p95, p99 per endpoint (not just average)
- **Error rate** — % of requests that fail, grouped by status code
- **Cache hit rate** — what % of requests are served from cache
- **Payload size** — track response sizes to detect unexpected growth
- **Retry rate** — high retry rate indicates unstable backend or bad network
- **Time to first byte (TTFB)** — separates network latency from server processing

---

## 10. Anti-Pattern Checklist

Scan the codebase for these common network anti-patterns:

**Request Management:**
- [ ] Making API calls in `build()` method or without proper state management
- [ ] No request deduplication — same API called multiple times simultaneously
- [ ] No timeout configuration — requests can hang indefinitely
- [ ] Retrying non-retryable errors (400, 401, 404)
- [ ] Retrying non-idempotent requests (POST) without idempotency keys
- [ ] No request cancellation when user navigates away

**Caching:**
- [ ] No caching layer — every screen visit makes a fresh network request
- [ ] Not using ETags / conditional requests for data that rarely changes
- [ ] Cache never invalidated — stale data shown indefinitely
- [ ] Cache not cleared on logout — previous user's data leaks to next user

**Payload & Performance:**
- [ ] Not using gzip/brotli compression for responses
- [ ] Parsing JSON on main isolate for large payloads (100+ items)
- [ ] Loading full-size images when thumbnails are available
- [ ] Not paginating list endpoints — loading hundreds of items at once
- [ ] Base64 encoding binary data in JSON instead of using multipart upload

**Connectivity:**
- [ ] Not handling connectivity changes — app crashes or hangs when offline
- [ ] Using `connectivity_plus` result as proof of internet (it only checks interface state)
- [ ] No offline queue for failed writes

**Configuration:**
- [ ] Hardcoded base URLs instead of using environment configuration
- [ ] Missing error interceptor — raw DioException propagating to UI layer
- [ ] `LogInterceptor` enabled in release builds (leaks headers, tokens, bodies to console)
- [ ] No API metrics/monitoring — flying blind in production
