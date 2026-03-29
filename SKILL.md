---
name: flutter-backend-optimizer
description: >
  Optimize Flutter app backend performance, data layer, and security — Firebase/Firestore reads,
  writes, and costs; Cloud Functions cold starts and execution; API/network layer (caching,
  request batching, retry logic, error handling); local database optimization (drift, SQLite,
  Hive, Isar — indexing, queries, migrations, cache eviction); background processing (Dart
  isolates, push notifications, background sync, WorkManager); build/deploy pipeline optimization
  (tree shaking, code splitting, CI/CD, app size reduction, Impeller); deep security hardening
  (obfuscation, reverse engineering protection, RASP, certificate pinning, secure storage,
  OWASP Mobile Top 10, root/jailbreak detection, API key protection, device attestation via
  Play Integrity / App Attest, release build security audit); and observability (structured
  logging, crash reporting, performance monitoring, custom traces, error budgets).

  Trigger when the user mentions: slow API calls, excessive Firestore reads, high Firebase costs,
  network inefficiency, background task issues, large APK/IPA size, slow builds, security audit,
  obfuscation, hardening a release build, protecting against reverse engineering, securing API
  keys, implementing certificate pinning, database optimization, slow queries, cache strategy,
  monitoring, crash reporting, logging, or any Flutter performance or security concern that is
  NOT purely UI/widget rendering.

  Also trigger when the user asks to audit, profile, or optimize the data layer, service layer,
  repository pattern, or backend integration of a Flutter app. Trigger when the user mentions
  OWASP, RASP, freeRASP, flutter_secure_storage, app hardening, tamper detection, device
  attestation, Play Integrity, App Attest, or security review. Even if they just say "my app is
  slow", "Firebase bill is too high", "is my app secure?", or "prepare for release", use this
  skill.

  Do NOT trigger for purely widget/rendering performance issues such as excessive widget rebuilds,
  animation jank, layout overflow, or shader compilation stutter — those are UI-layer concerns.
  Do NOT trigger for UI design, theming, navigation, or state management architecture questions
  unless they directly relate to data-layer performance or caching.
---

# Flutter Backend Optimizer

Systematic backend performance optimization and security hardening for Flutter mobile apps.
This skill covers everything behind the UI layer: how data flows in, how it's stored locally,
how it's cached, how background work runs, how the app is built and deployed, how it's
monitored in production, and how it's protected against attack.

## When to Use

- Firebase/Firestore cost or performance issues
- Slow or redundant API calls
- Missing or broken caching strategies
- Local database optimization (drift, Hive, Isar, SQLite)
- Background processing problems (isolates, sync, notifications)
- Large build sizes, slow CI/CD, inefficient deploy pipelines
- Security audit, release hardening, obfuscation review
- OWASP compliance check, RASP integration, certificate pinning
- Device attestation (Play Integrity API, App Attest)
- API key exposure concerns, secure storage implementation
- Crash reporting, performance monitoring, structured logging
- General "my app is slow" complaints where the bottleneck is NOT widget rendering
- "Is my app secure?" or "prepare for production release" requests

## When NOT to Use

- Pure widget rendering performance (excessive rebuilds, animation jank, shader stutter)
- UI design, theming, or navigation architecture
- State management architecture (unless it directly impacts data-layer performance)
- Widget testing or golden tests (use testing-focused skills instead)

## Optimization Workflow

Follow this sequence for any optimization request:

### Phase 1 — Audit

1. **Identify the bottleneck domain.** Ask or infer which area is the problem:
   - Firebase/Firestore → read `references/firebase.md`
   - API/Network → read `references/network.md`
   - Local Database → read `references/database.md`
   - Background Processing → read `references/background.md`
   - Build/Deploy → read `references/build-deploy.md`
   - Security/Hardening → read `references/security.md`
   - Observability/Monitoring → read `references/observability.md`
   - Package versions/docs → read `references/docs-and-packages.md`

2. **Gather metrics.** Before optimizing, establish a baseline. Use concrete profiling tools:
   - Firebase: Firestore reads/writes per session (Firebase Console → Usage tab), Cloud Function cold start time (Cloud Console → Cloud Functions → Logs), monthly bill (Billing → Reports)
   - Network: API response times (DevTools Network tab or Dio LogInterceptor), number of requests per screen, payload sizes (Content-Length headers)
   - Database: query execution time (drift `.watch()` with Stopwatch, Hive box open time), database file size on disk, number of indexes
   - Background: isolate spawn time (`Stopwatch` around `Isolate.run()`), sync frequency and duration, battery impact (Android Battery Historian, Xcode Energy Gauge)
   - Build: APK/IPA size (`flutter build apk --analyze-size`), build time (CI logs or local `time flutter build`), tree-shaking effectiveness (size analysis JSON in DevTools)
   - Observability: crash-free rate (Crashlytics/Sentry dashboard), p50/p95 API latency (Firebase Performance or custom traces), error rate per endpoint

3. **Scan the codebase** for common anti-patterns using the checklist in each reference file.

4. **Check package versions.** Read `references/docs-and-packages.md` and compare against the user's `pubspec.yaml`. Flag outdated packages with known security or performance fixes.

### Phase 2 — Optimize

Apply fixes in priority order (highest impact first):

1. **Eliminate waste** — Remove redundant reads, duplicate API calls, unnecessary rebuilds of data layers, unindexed database queries
2. **Add caching** — Implement appropriate caching at every layer (Firestore offline, HTTP cache, in-memory LRU, local database)
3. **Batch and defer** — Batch writes, debounce searches, defer non-critical network calls, use write-behind caching
4. **Parallelize** — Use `Future.wait()`, `Isolate.run()` for heavy computation, concurrent API calls where independent
5. **Reduce payload** — Paginate, use field masks / GraphQL field selection, compress, use efficient serialization (code-gen, not runtime)
6. **Harden** — Apply security fixes discovered during audit (secrets exposure, missing pinning, no RASP)
7. **Instrument** — Add monitoring for the optimized paths so regressions are caught early

### Phase 3 — Validate

1. **Profile again** — Run the same profiling from Phase 1 to confirm improvement against baseline
2. **Check for regressions** — Memory leaks (DevTools Memory tab), increased battery drain, slower cold start
3. **Verify error handling** — Optimized paths must still handle errors gracefully (timeout, offline, server error)
4. **Test edge cases** — Offline/poor-network scenarios, large datasets, empty states, concurrent access
5. **Review observability** — Confirm crash reporting still works, new traces are firing, no sensitive data in logs
6. **Document the improvement** — Note before/after metrics in the PR description or commit message

## Key Principles

- **Measure first, optimize second.** Never guess — profile with DevTools, Firebase console, or network inspector.
- **Cache aggressively, invalidate precisely.** Stale data is worse than slow data.
- **Fail gracefully.** Every optimization must preserve error handling and offline behavior.
- **Cost-aware.** Especially with Firebase — fewer reads/writes directly saves money.
- **Don't break the architecture.** Optimizations should fit within clean architecture / repository pattern, not bypass it.
- **Defense in depth.** Security is layered — obfuscation + RASP + pinning + secure storage + server-side validation + device attestation.
- **Never trust the client.** All security-critical decisions must be validated server-side.
- **Keep dependencies current.** Outdated packages are the #1 supply chain risk. Always check changelogs before upgrading.
- **Verify with live docs.** Reference `docs-and-packages.md` to fetch current Flutter documentation and package versions.
- **Observe everything.** You can't fix what you can't see — structured logging, crash reporting, and performance traces are not optional.
- **Optimize for the p95, not the average.** The worst 5% of user experiences define your app's reputation.

## Reference Files

Read the relevant reference file(s) based on the optimization domain:

| Domain | File | When to read |
|--------|------|-------------|
| Firebase & Firestore | `references/firebase.md` | Firestore queries, Cloud Functions, Firebase Auth, Storage, costs, Data Bundles |
| API & Network | `references/network.md` | REST/GraphQL calls, caching, batching, retry, connectivity, WebSocket |
| Local Database | `references/database.md` | drift/SQLite, Hive, Isar — indexes, queries, migrations, cache eviction |
| Background Processing | `references/background.md` | Isolates, background fetch, push notifications, sync, WorkManager |
| Build & Deploy | `references/build-deploy.md` | APK/IPA size, tree shaking, CI/CD, flavors, Impeller, code push |
| Security & Hardening | `references/security.md` | Obfuscation, RASP, cert pinning, secure storage, OWASP, device attestation, release audit |
| Observability | `references/observability.md` | Crash reporting, performance monitoring, structured logging, custom traces, error budgets |
| Docs & Packages | `references/docs-and-packages.md` | Live documentation links, pub.dev package versions, changelogs |

## Quick Wins Checklist

Before diving deep, check these common low-effort/high-impact items.
Each item maps to a reference file — see that file for implementation details.

**Performance** (see `firebase.md`, `network.md`, `database.md`):
- [ ] Firestore queries use `.limit()` and field-specific queries (no full-collection reads)
- [ ] Firestore offline persistence is enabled with appropriate cache size
- [ ] HTTP client uses connection keep-alive and response caching
- [ ] Images use `cached_network_image` or equivalent with proper cache headers
- [ ] JSON serialization uses code generation (`json_serializable`/`freezed`), not runtime reflection
- [ ] API calls are deduplicated (same request doesn't fire twice simultaneously)
- [ ] Local database has indexes on frequently queried columns
- [ ] Database queries use projections (select only needed columns)
- [ ] Background work uses `workmanager` or equivalent, not raw timers
- [ ] `--split-debug-info` and `--obfuscate` flags are set for release builds
- [ ] Unused packages are removed from `pubspec.yaml`
- [ ] ProGuard/R8 (Android) is enabled for release builds

**Security** (see `security.md`):
- [ ] No hardcoded API keys or secrets in source code (`grep -r "api_key\|secret\|password" lib/`)
- [ ] Sensitive data in `flutter_secure_storage`, NOT `SharedPreferences`
- [ ] All traffic over HTTPS — `cleartextTrafficPermitted="false"` in Android network config
- [ ] Certificate pinning on production API endpoints
- [ ] freeRASP integrated for root/jailbreak/tamper/debugger detection
- [ ] Device attestation (Play Integrity / App Attest) for critical operations
- [ ] No `print()` or `debugPrint()` with sensitive data in release builds
- [ ] Firebase API keys restricted in Google Cloud Console
- [ ] Firebase App Check enabled for production
- [ ] WebView (if used) has JavaScript disabled or tightly scoped

**Observability** (see `observability.md`):
- [ ] Crash reporting (Crashlytics or Sentry) integrated and tested
- [ ] Performance monitoring with custom traces on critical paths
- [ ] Structured logging with severity levels (no raw `print()` in production)
- [ ] Error budgets defined for crash-free rate and API latency

**Package Hygiene** (see `docs-and-packages.md`):
- [ ] `pubspec.lock` committed to git
- [ ] All packages on latest stable version (`flutter pub outdated`)
- [ ] Changelogs reviewed for security patches before upgrading
- [ ] No deprecated packages in use
