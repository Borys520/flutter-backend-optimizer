# Background Processing Optimization Reference

## Table of Contents
1. Dart Isolates (compute vs Isolate.run vs Long-Running)
2. Background Fetch & Sync
3. Push Notifications
4. WorkManager / Background Tasks
5. Platform Channels Optimization
6. Battery & Resource Awareness
7. Memory Management & Profiling
8. Anti-Pattern Checklist

---

## 1. Dart Isolates (compute vs Isolate.run vs Long-Running)

### When to Use Isolates
- JSON parsing of large payloads (>100 items or >100KB)
- Image processing (compression, resizing, filters)
- Cryptographic operations (hashing, encryption)
- Complex data transformations or aggregations
- File I/O operations on large files
- Database migrations or bulk inserts
- Any computation that takes >16ms (one frame at 60fps)

### Isolate.run() — Modern, Preferred (Dart 2.19+)
```dart
// Best for one-shot heavy computation — lighter than compute()
final result = await Isolate.run(() {
  final list = jsonDecode(jsonString) as List;
  return list.map((e) => Item.fromJson(e as Map<String, dynamic>)).toList();
});
```
- **Use this by default** — it's the modern replacement for `compute()`
- Lighter than `compute()` because it doesn't depend on the Flutter framework layer
- Works in pure Dart code (no Flutter dependency needed)
- Spawns an isolate, runs the closure, returns the result, kills the isolate
- Overhead: ~20-80ms to spawn — not worth it for tasks under 50ms

### compute() — Flutter-Specific Legacy
```dart
// Only use if you need Flutter framework bindings in the isolate
final result = await compute(parseJsonList, jsonString);

// The function must be top-level or static
List<Item> parseJsonList(String json) {
  final list = jsonDecode(json) as List;
  return list.map((e) => Item.fromJson(e as Map<String, dynamic>)).toList();
}
```
- `compute()` wraps `Isolate.run()` with Flutter-specific setup
- Overhead: ~50-150ms to spawn (higher than `Isolate.run()` due to Flutter binding initialization)
- **Prefer `Isolate.run()`** unless you specifically need Flutter bindings in the isolate
- The function must be top-level or static (no closures capturing state)

### Decision Matrix
| Scenario | Use | Why |
|----------|-----|-----|
| One-shot computation (JSON parse, hash) | `Isolate.run()` | Lightest overhead, modern API |
| Need Flutter bindings in isolate | `compute()` | Sets up Flutter binding |
| Repeated heavy work (real-time processing) | Long-running isolate | Reuse avoids spawn overhead |
| Quick task (<50ms) | Main isolate | Isolate overhead > task time |
| Multiple parallel heavy tasks | Isolate pool (2-4) | Matches CPU core count |

### Long-Running Isolates
```dart
// For tasks that benefit from a persistent isolate
class IsolateWorker {
  late final Isolate _isolate;
  late final SendPort _sendPort;
  final _receivePort = ReceivePort();
  final _responseCompleters = <int, Completer<dynamic>>{};
  final _sendPortCompleter = Completer<SendPort>();
  int _nextId = 0;

  Future<void> init() async {
    // Listen ONCE for all messages — first is the SendPort, rest are responses
    _receivePort.listen((message) {
      if (message is SendPort) {
        _sendPortCompleter.complete(message);
      } else if (message is List && message.length == 2) {
        final id = message[0] as int;
        _responseCompleters.remove(id)?.complete(message[1]);
      }
    });

    _isolate = await Isolate.spawn(_isolateEntry, _receivePort.sendPort);
    _sendPort = await _sendPortCompleter.future;
  }

  Future<T> process<T>(dynamic input) {
    final id = _nextId++;
    final completer = Completer<T>();
    _responseCompleters[id] = completer;
    _sendPort.send([id, input]);
    return completer.future;
  }

  void dispose() {
    _isolate.kill(priority: Isolate.beforeNextEvent);
    _receivePort.close();
    for (final c in _responseCompleters.values) {
      c.completeError(StateError('Worker disposed'));
    }
    _responseCompleters.clear();
  }

  static void _isolateEntry(SendPort mainSendPort) {
    final receivePort = ReceivePort();
    mainSendPort.send(receivePort.sendPort);

    receivePort.listen((message) {
      final id = message[0] as int;
      final input = message[1];
      final result = _heavyComputation(input);
      mainSendPort.send([id, result]);
    });
  }
}
```
- Use when you need repeated heavy computation (e.g., real-time data processing, image pipeline)
- Isolates don't share memory — pass data via SendPort/ReceivePort (data is copied)
- Keep message payloads small — large objects are expensive to copy between isolates

### Isolate Performance Tips
- **Reuse isolates** for repeated tasks — spawning is expensive
- **Minimize data transfer** — send only what's needed, not entire app state
- **Use `TransferableTypedData`** for large byte arrays — zero-copy transfer
- **Don't overdo it** — on low-end devices, too many isolates compete for CPU cores
- **Pool isolates** for parallel tasks — 2-4 isolates max on mobile (matches CPU core count)
- **Avoid `rootIsolateToken`** unless you need platform channel access from the isolate

---

## 2. Background Fetch & Sync

### Background Fetch with WorkManager
```dart
// Cross-platform background fetch
await Workmanager().initialize(callbackDispatcher);
await Workmanager().registerPeriodicTask(
  'sync-data',
  'syncTask',
  frequency: const Duration(hours: 1),
  constraints: Constraints(
    networkType: NetworkType.connected,
    requiresBatteryNotLow: true,
  ),
);

@pragma('vm:entry-point')
void callbackDispatcher() {
  Workmanager().executeTask((task, inputData) async {
    // IMPORTANT: This runs in a separate isolate — no access to main app state
    // Initialize only what you need
    await _initDependencies();

    switch (task) {
      case 'syncTask':
        final needsSync = await _checkSyncNeeded();
        if (!needsSync) return true; // Skip unnecessary work
        await _syncPendingData();
        return true;
      default:
        return false;
    }
  });
}
```

### Data Sync Strategy
- **Incremental sync** — only sync changed data since last sync timestamp. Never re-sync everything.
- **Conflict resolution** — define strategy upfront (last-write-wins, server-wins, manual merge)
- **Sync priority** — critical data first (auth tokens, user profile), then non-critical (cached feeds)
- **Compress sync payloads** — especially for initial full sync. Use gzip on the request body.
- **Checkpoint progress** — if sync is interrupted, resume from last checkpoint, don't restart
- **Idempotent sync operations** — syncing the same data twice should produce the same result
- **Sync status tracking** — persist last sync time, pending count, and failure reason for debugging

### Background Fetch Constraints
- iOS limits background fetch to **~30 seconds** of execution time
- Android Doze mode limits background work — WorkManager handles this correctly
- OS determines actual frequency — requesting every 15 min may actually run every 1-2 hours
- **Always check if sync is actually needed** before doing work — avoid wasted background execution
- iOS **BGAppRefreshTask** is the only way to get periodic background execution on iOS
- Android 12+ requires `SCHEDULE_EXACT_ALARM` permission for exact-time scheduling

---

## 3. Push Notifications

### FCM Optimization
```dart
// Handle different message types efficiently
FirebaseMessaging.onMessage.listen((RemoteMessage message) {
  // Foreground — update UI state directly, minimize notification display
  if (message.data.isNotEmpty) {
    _handleDataMessage(message.data);
  }
});

FirebaseMessaging.onBackgroundMessage(_backgroundHandler);

@pragma('vm:entry-point')
Future<void> _backgroundHandler(RemoteMessage message) async {
  // Background — MINIMAL work only
  // DO NOT initialize full app — only init what's strictly needed
  await Firebase.initializeApp();
  await _processMinimalUpdate(message.data);
  // NO: await GetIt.I.setupAllDependencies();
  // NO: await AppRouter.initialize();
}
```

### Notification Performance
- **Use data messages** over notification messages when you need to process data silently
- **Keep background handlers minimal** — initialize only what's needed, not the full app dependency tree
- **Topic-based subscriptions** over individual tokens for broadcast messages — more efficient server-side
- **Batch notification sends** server-side — don't send one notification per event
- **Collapse key** — use `collapseKey` to replace outdated notifications instead of stacking
- **TTL (time-to-live)** — set appropriate TTL so outdated notifications aren't delivered (e.g., "your ride is arriving" shouldn't arrive 2 hours late)

### Token Management
- **Cache FCM token** locally — don't re-fetch on every app start
- **Listen to token refresh** — `FirebaseMessaging.instance.onTokenRefresh`
- **Update server token** only when it changes, not on every app launch
- **Handle token invalidation** — delete old token from server when user logs out or reinstalls
- **Multi-device** — maintain a list of tokens per user, not just one token

---

## 4. WorkManager / Background Tasks

### Task Types
- **One-off tasks** — single execution (e.g., upload pending files after connectivity returns)
- **Periodic tasks** — recurring (e.g., sync every 6 hours)
- **Unique tasks** — won't duplicate if already scheduled

### Best Practices
```dart
// Register unique periodic task (won't duplicate)
await Workmanager().registerPeriodicTask(
  'unique-sync-task',         // Unique name
  'periodicSync',             // Task identifier
  frequency: const Duration(hours: 6),
  existingWorkPolicy: ExistingWorkPolicy.keep,  // Don't reschedule if exists
  constraints: Constraints(
    networkType: NetworkType.connected,
    requiresBatteryNotLow: true,
    requiresCharging: false,
  ),
  backoffPolicy: BackoffPolicy.exponential,
  initialDelay: const Duration(minutes: 15),
  inputData: {'lastSyncTime': DateTime.now().toIso8601String()},
);
```

- **Set constraints** — don't run background tasks when battery is low or no network
- **Use exponential backoff** for failing tasks
- **Keep tasks short** — under 10 minutes on Android, under 30 seconds on iOS
- **Use `existingWorkPolicy`** to prevent duplicate scheduled tasks
- **Tag tasks** for bulk management (cancel all tasks of a type)
- **Pass input data** — send context the task needs (last sync time, user ID)
- **Return `false` on permanent failure** to stop retries; `true` on success

### Task Debugging
```dart
// Log task execution for debugging
@pragma('vm:entry-point')
void callbackDispatcher() {
  Workmanager().executeTask((task, inputData) async {
    final stopwatch = Stopwatch()..start();
    try {
      // ... task work ...
      stopwatch.stop();
      await _logTaskMetric(task, stopwatch.elapsedMilliseconds, success: true);
      return true;
    } catch (e, stack) {
      stopwatch.stop();
      await _logTaskMetric(task, stopwatch.elapsedMilliseconds, success: false, error: e);
      // Report to crash reporting (Crashlytics/Sentry)
      return false;
    }
  });
}
```

---

## 5. Platform Channels Optimization

### Efficient Communication
- **Batch platform channel calls** — each call has overhead (~0.1-1ms), batch when possible
- **Use EventChannel** for streams of data from native → Dart (not repeated MethodChannel calls)
- **Use BasicMessageChannel** for high-frequency, low-overhead communication
- **Avoid large data transfers** — pass references or file paths instead of raw bytes

### Common Optimizations
```dart
// BAD: Multiple calls to native — 3 round trips
final name = await channel.invokeMethod('getUserName');
final email = await channel.invokeMethod('getUserEmail');
final avatar = await channel.invokeMethod('getUserAvatar');

// GOOD: Single call returning all data — 1 round trip
final userData = await channel.invokeMethod<Map>('getUserData');

// BEST: Use Pigeon for type-safe, code-generated channels
@HostApi()
abstract class UserApi {
  UserData getUserData();
}
```

### Pigeon / ffigen
- Use **Pigeon** for type-safe platform channel code generation — eliminates manual serialization and reduces errors
- Use **ffigen** for direct C/C++ interop via `dart:ffi` — bypasses platform channels entirely, ~100x faster
- Both reduce boilerplate and are more performant than manual MethodChannel
- **Pigeon** is maintained by the Flutter team — prefer it over hand-rolled channels

---

## 6. Battery & Resource Awareness

### Battery-Conscious Design
- **Check battery level** before starting heavy background work:
  ```dart
  final batteryLevel = await Battery().batteryLevel;
  if (batteryLevel < 20) {
    _deferNonCriticalWork();
  }
  ```
- **Reduce sync frequency** on low battery (e.g., every 6 hours instead of every 1 hour)
- **Use constraints** in WorkManager (`requiresBatteryNotLow: true`)
- **Avoid wake locks** unless absolutely necessary (e.g., active navigation, music playback)
- **Batch network requests** — fewer connections = less radio usage = better battery

### Network-Aware Behavior
- **Detect connection type** (WiFi vs cellular) and adjust behavior:
  ```dart
  final connectivityResult = await Connectivity().checkConnectivity();
  final isWifi = connectivityResult.contains(ConnectivityResult.wifi);

  if (isWifi) {
    _prefetchLargeContent();
    _uploadPendingPhotos();
  } else {
    _useCompressedImages();
    _deferLargeUploads();
  }
  ```
- **Defer large uploads** to WiFi
- **Reduce image quality** on cellular
- **Pre-fetch content** on WiFi for offline use
- **Respect Data Saver mode** on Android — check `ConnectivityResult` for metered networks

### App Lifecycle Management
```dart
class AppLifecycleManager with WidgetsBindingObserver {
  @override
  void didChangeAppLifecycleState(AppLifecycleState state) {
    switch (state) {
      case AppLifecycleState.paused:
        // App going to background
        _cancelNonEssentialTimers();
        _pauseRealtimeSubscriptions();
        _flushPendingAnalytics();
        _releaseImageCaches();
        break;
      case AppLifecycleState.resumed:
        // App coming to foreground
        _restoreRealtimeSubscriptions();
        _syncPendingChanges();
        _refreshExpiredCaches();
        break;
      case AppLifecycleState.detached:
        // App being terminated
        _persistCriticalState();
        break;
      case AppLifecycleState.inactive:
      case AppLifecycleState.hidden:
        break;
    }
  }
}
```

---

## 7. Memory Management & Profiling

### Common Memory Leaks in Background Processing
```dart
// LEAK: Stream subscription never cancelled
class BadService {
  void init() {
    FirebaseFirestore.instance.collection('items').snapshots().listen((snapshot) {
      // This listener runs forever, even if BadService is "disposed"
    });
  }
}

// FIXED: Track and cancel subscriptions
class GoodService {
  final _subscriptions = <StreamSubscription>[];

  void init() {
    _subscriptions.add(
      FirebaseFirestore.instance.collection('items').snapshots().listen((snapshot) {
        // ...
      }),
    );
  }

  void dispose() {
    for (final sub in _subscriptions) {
      sub.cancel();
    }
    _subscriptions.clear();
  }
}
```

### Memory Profiling Checklist
- **Use DevTools Memory tab** to track allocations and identify leaks
- **Watch for growing object counts** — if a class's instance count only goes up, it's leaking
- **Check after navigation** — navigate away from a screen, force GC, check if the screen's objects are freed
- **Profile isolate memory** — each isolate has its own heap; 4 isolates = 4x memory pressure
- **Monitor with `ProcessInfo`**:
  ```dart
  if (kDebugMode) {
    final rss = ProcessInfo.currentRss; // Resident Set Size
    final maxRss = ProcessInfo.maxRss;
    debugPrint('Memory: ${rss ~/ 1024 ~/ 1024}MB / ${maxRss ~/ 1024 ~/ 1024}MB');
  }
  ```

### Preventing Leaks
- **Always cancel timers** — `Timer.periodic` runs forever if not cancelled
- **Always cancel stream subscriptions** — especially Firestore, WebSocket, and platform channel streams
- **Dispose isolates** — `isolate.kill()` when no longer needed
- **Use `CancelableOperation`** from `package:async` for cancellable futures
- **WeakReference** — use for caches that should be GC'd under memory pressure (Dart 2.17+)

---

## 8. Anti-Pattern Checklist

Scan the codebase for these common background processing anti-patterns:

**Isolates:**
- [ ] Heavy computation on the main isolate (JSON parsing of large lists, image processing, crypto)
- [ ] Using `compute()` when `Isolate.run()` would suffice (unnecessary Flutter overhead)
- [ ] Spawning a new isolate for every small task (overhead > task time)
- [ ] Not disposing isolates after use — memory leak
- [ ] Transferring large objects between isolates instead of using `TransferableTypedData`

**Background Tasks:**
- [ ] Using `Timer.periodic` for background sync instead of WorkManager
- [ ] Push notification background handler initializing the full app dependency tree
- [ ] Not setting constraints on background tasks (running on low battery, no network)
- [ ] Missing `@pragma('vm:entry-point')` on background entry points (crashes in release builds)
- [ ] Full data sync instead of incremental sync on every background execution
- [ ] Not checking if work is actually needed before executing background task

**Lifecycle & Resources:**
- [ ] Not listening to app lifecycle changes to adjust background work
- [ ] Platform channel calls in a loop instead of batching
- [ ] Leaked stream subscriptions to platform channels, Firestore, or WebSocket
- [ ] Leaked `Timer.periodic` instances that run forever
- [ ] Not cancelling pending futures when user navigates away
- [ ] No memory profiling — unaware of memory growth in production

**Notifications:**
- [ ] FCM token sent to server on every app launch instead of only on change
- [ ] No notification TTL — stale notifications delivered hours late
- [ ] No collapse key — duplicate notifications stacking up
