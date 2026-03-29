# Observability & Monitoring Reference

## Table of Contents
1. Structured Logging
2. Crash Reporting
3. Performance Monitoring
4. Custom Traces & Metrics
5. Error Budgets & Alerting
6. Analytics Optimization
7. Production Debugging
8. Anti-Pattern Checklist

---

## 1. Structured Logging

### Why Structured Logging
`print()` and `debugPrint()` are useless in production. Structured logging gives you:
- Severity levels (debug, info, warning, error, fatal)
- Contextual data (user ID, screen, session, device info)
- Searchability in log aggregation tools
- Automatic filtering (show errors only in production, everything in debug)

### Logger Setup
```dart
import 'package:logger/logger.dart';

// Production-safe logger configuration
class AppLogger {
  static late final Logger _logger;

  static void init({required bool isProduction}) {
    _logger = Logger(
      printer: isProduction
          ? _ProductionPrinter()   // Structured JSON output
          : PrettyPrinter(         // Human-readable for development
              methodCount: 2,
              errorMethodCount: 8,
              lineLength: 120,
              colors: true,
            ),
      level: isProduction ? Level.warning : Level.debug,
      filter: isProduction ? ProductionFilter() : DevelopmentFilter(),
    );
  }

  static void debug(String message, [Map<String, dynamic>? context]) {
    _logger.d(context != null ? '$message | $context' : message);
  }
  static void info(String message, [Map<String, dynamic>? context]) {
    _logger.i(context != null ? '$message | $context' : message);
  }
  static void warning(String message, [Map<String, dynamic>? context]) {
    _logger.w(context != null ? '$message | $context' : message);
  }
  static void error(String message, [dynamic error, StackTrace? stackTrace]) {
    _logger.e(message, error: error, stackTrace: stackTrace);
  }
  static void fatal(String message, [dynamic error, StackTrace? stackTrace]) {
    _logger.f(message, error: error, stackTrace: stackTrace);
  }
}

// Production printer — outputs structured data for log aggregation
class _ProductionPrinter extends LogPrinter {
  @override
  List<String> log(LogEvent event) {
    final output = {
      'level': event.level.name,
      'message': event.message,
      'time': DateTime.now().toIso8601String(),
      if (event.error != null) 'error': event.error.toString(),
      if (event.stackTrace != null) 'stackTrace': event.stackTrace.toString(),
    };
    return [jsonEncode(output)];
  }
}
```

### Log Hygiene Rules
```dart
// NEVER log sensitive data
AppLogger.info('User logged in', {'userId': userId});     // OK: user ID
AppLogger.info('User logged in', {'email': userEmail});   // BAD: PII
AppLogger.info('Auth token: $token');                     // CRITICAL: never log tokens
AppLogger.info('API call', {'url': url});                 // OK: URL without query params
AppLogger.info('API call', {'url': urlWithApiKey});       // BAD: URL with API key

// DO log operational data
AppLogger.info('Product loaded', {'id': productId, 'source': 'cache'});
AppLogger.warning('Cache miss', {'key': cacheKey, 'ttl': ttlSeconds});
AppLogger.error('API failed', error, stackTrace);
```

### Per-Screen / Per-Feature Logging
```dart
// Tag logs with screen/feature context for easier filtering
class ScreenLogger {
  final String screenName;
  const ScreenLogger(this.screenName);

  void info(String message, [Map<String, dynamic>? data]) {
    AppLogger.info('[$screenName] $message', data);
  }

  void error(String message, [dynamic error, StackTrace? stackTrace]) {
    AppLogger.error('[$screenName] $message', error, stackTrace);
  }
}

// Usage
class ProductDetailScreen extends StatefulWidget {
  static const _log = ScreenLogger('ProductDetail');

  // ...
  void _loadProduct() {
    _log.info('Loading product', {'id': productId});
    // ...
  }
}
```

---

## 2. Crash Reporting

### Firebase Crashlytics Setup
```dart
import 'package:firebase_crashlytics/firebase_crashlytics.dart';

Future<void> initCrashlytics() async {
  // Pass all uncaught Flutter errors to Crashlytics
  FlutterError.onError = FirebaseCrashlytics.instance.recordFlutterFatalError;

  // Pass all uncaught async errors to Crashlytics
  PlatformDispatcher.instance.onError = (error, stack) {
    FirebaseCrashlytics.instance.recordError(error, stack, fatal: true);
    return true;
  };

  // Disable in debug mode to avoid noise
  await FirebaseCrashlytics.instance.setCrashlyticsCollectionEnabled(!kDebugMode);
}
```

### Sentry Setup (Alternative)
```dart
import 'package:sentry_flutter/sentry_flutter.dart';

Future<void> main() async {
  await SentryFlutter.init(
    (options) {
      options.dsn = const String.fromEnvironment('SENTRY_DSN');
      options.tracesSampleRate = 0.2; // 20% of transactions for performance
      options.profilesSampleRate = 0.1; // 10% of transactions for profiling
      options.environment = const String.fromEnvironment('ENV', defaultValue: 'development');
      options.beforeSend = (event, hint) {
        // Strip PII before sending
        return _sanitizeEvent(event);
      };
    },
    appRunner: () => runApp(MyApp()),
  );
}
```

### Enriching Crash Reports
```dart
// Set user context for crash correlation
void onUserLogin(User user) {
  // Crashlytics
  FirebaseCrashlytics.instance.setUserIdentifier(user.id);
  FirebaseCrashlytics.instance.setCustomKey('plan', user.planType);
  FirebaseCrashlytics.instance.setCustomKey('appVersion', appVersion);

  // Sentry
  Sentry.configureScope((scope) {
    scope.setUser(SentryUser(id: user.id));
    scope.setTag('plan', user.planType);
  });
}

// Add breadcrumbs for navigation trail
void onScreenChange(String screenName) {
  FirebaseCrashlytics.instance.log('Navigated to $screenName');

  Sentry.addBreadcrumb(Breadcrumb(
    message: 'Navigated to $screenName',
    category: 'navigation',
  ));
}

// Log non-fatal errors with context
void onApiError(String endpoint, int statusCode, dynamic error) {
  FirebaseCrashlytics.instance.recordError(
    error,
    StackTrace.current,
    reason: 'API error: $endpoint returned $statusCode',
    fatal: false,
  );
}
```

### Debug Symbol Upload
```bash
# Crashlytics — upload symbols after release build
firebase crashlytics:symbols:upload \
  --app=YOUR_APP_ID \
  build/symbols/

# Sentry — upload symbols
sentry-cli upload-dif \
  --org your-org \
  --project your-project \
  build/symbols/
```
- **Always upload symbols** — without them, stack traces are unreadable (obfuscated)
- Automate symbol upload in CI/CD pipeline
- Keep symbols for every release version (don't overwrite)

---

## 3. Performance Monitoring

### Firebase Performance Monitoring
```dart
import 'package:firebase_performance/firebase_performance.dart';

// Automatic HTTP monitoring — add interceptor to Dio
class FirebasePerfInterceptor extends Interceptor {
  final _metrics = <RequestOptions, HttpMetric>{};

  @override
  void onRequest(RequestOptions options, RequestInterceptorHandler handler) {
    final metric = FirebasePerformance.instance.newHttpMetric(
      options.uri.toString(),
      _mapMethod(options.method),
    );
    metric.start();
    _metrics[options] = metric;
    handler.next(options);
  }

  @override
  void onResponse(Response response, ResponseInterceptorHandler handler) {
    final metric = _metrics.remove(response.requestOptions);
    if (metric != null) {
      metric.responsePayloadSize = response.data.toString().length;
      metric.httpResponseCode = response.statusCode;
      metric.responseContentType = response.headers.value('content-type');
      metric.stop();
    }
    handler.next(response);
  }

  @override
  void onError(DioException err, ErrorInterceptorHandler handler) {
    final metric = _metrics.remove(err.requestOptions);
    if (metric != null) {
      metric.httpResponseCode = err.response?.statusCode ?? 0;
      metric.stop();
    }
    handler.next(err);
  }

  HttpMethod _mapMethod(String method) => switch (method.toUpperCase()) {
    'GET' => HttpMethod.Get,
    'POST' => HttpMethod.Post,
    'PUT' => HttpMethod.Put,
    'DELETE' => HttpMethod.Delete,
    'PATCH' => HttpMethod.Patch,
    _ => HttpMethod.Get,
  };
}
```

### Sentry Performance (Alternative)
```dart
// Sentry auto-instruments: HTTP requests, file I/O, navigation
// Add custom spans for business logic:
final transaction = Sentry.startTransaction('loadProductPage', 'ui.load');

final fetchSpan = transaction.startChild('http.fetch', description: 'Fetch product data');
final product = await api.getProduct(id);
fetchSpan.finish();

final renderSpan = transaction.startChild('ui.render', description: 'Render product page');
// ... widget build ...
renderSpan.finish();

transaction.finish();
```

---

## 4. Custom Traces & Metrics

### Defining Critical Paths
Instrument the user journeys that matter most:

```dart
// App startup time
class StartupTracer {
  static final _stopwatch = Stopwatch();

  static void markStart() => _stopwatch.start();

  static void markFirstFrame() {
    _stopwatch.stop();
    final trace = FirebasePerformance.instance.newTrace('app_startup');
    trace.start();
    trace.putMetric('duration_ms', _stopwatch.elapsedMilliseconds);
    trace.putAttribute('coldStart', 'true');
    trace.stop();

    AppLogger.info('App startup', {'durationMs': _stopwatch.elapsedMilliseconds});
  }
}

// Screen load time
class ScreenLoadTracer {
  Trace? _trace;

  void startTrace(String screenName) {
    _trace = FirebasePerformance.instance.newTrace('screen_load_$screenName');
    _trace?.start();
  }

  void markDataLoaded() {
    _trace?.putMetric('data_loaded_ms', _trace?.getAttribute('start') as int? ?? 0);
  }

  void markRenderComplete() {
    _trace?.stop();
    _trace = null;
  }
}
```

### Key Metrics to Track
| Metric | What it measures | Target |
|--------|-----------------|--------|
| App cold start | Time from launch to first frame | < 2 seconds |
| App warm start | Time from background to interactive | < 500ms |
| Screen load (TTID) | Time to interactive on key screens | < 1 second |
| API latency (p95) | 95th percentile response time | < 2 seconds |
| Cache hit rate | % of data requests served from cache | > 70% |
| Error rate | % of API calls that fail | < 1% |
| Crash-free rate | % of sessions without crashes | > 99.5% |
| Frame render time | Time per frame (target 16ms for 60fps) | < 16ms p95 |

### Business Metrics
```dart
// Track business-critical flows
void trackPurchaseFlow(String step, {Map<String, dynamic>? data}) {
  final trace = FirebasePerformance.instance.newTrace('purchase_flow');
  trace.putAttribute('step', step);
  if (data != null) {
    data.forEach((key, value) => trace.putAttribute(key, value.toString()));
  }
  trace.start();
  trace.stop();
}

// Example: Track time from "Add to Cart" to "Payment Complete"
// This helps identify where users drop off and which steps are slow
```

---

## 5. Error Budgets & Alerting

### What Is an Error Budget
An error budget defines the acceptable level of unreliability. If your target is 99.5% crash-free sessions, your error budget is 0.5% — you can "spend" 0.5% of sessions on crashes before it's a problem.

### Defining Error Budgets
```
Target crash-free rate: 99.5%
Monthly active sessions: 100,000
Error budget: 500 crash sessions per month

If current crash-free rate drops below 99.5%:
  → Stop feature work, focus on stability
  → Investigate top crashers
  → Ship hotfix (Shorebird if critical)
```

### Alert Configuration

**Crashlytics Alerts (Firebase Console):**
- Velocity alert: triggers when a new crash affects >1% of users in an hour
- Regression alert: triggers when a previously fixed crash reappears

**Custom Alerts (via Cloud Functions):**
```javascript
// Cloud Function that monitors error rate and alerts
exports.monitorErrorRate = functions.pubsub
  .schedule('every 1 hours')
  .onRun(async () => {
    const errorRate = await getErrorRateLastHour();
    if (errorRate > 0.01) { // > 1% error rate
      await sendSlackAlert(`Error rate spike: ${(errorRate * 100).toFixed(2)}%`);
    }
  });
```

### Incident Response Playbook
1. **Detect** — alert fires (crash spike, latency increase, error rate spike)
2. **Assess severity** — what % of users affected? Is it a regression?
3. **Triage** — check Crashlytics/Sentry for stack trace, device, OS version
4. **Fix** — hotfix via Shorebird (Dart-only) or emergency App/Play Store release
5. **Verify** — monitor error rate after fix deployment
6. **Post-mortem** — document what happened, why, and how to prevent recurrence

---

## 6. Analytics Optimization

### Analytics Best Practices
```dart
// Track meaningful events, not everything
void trackEvent(String name, {Map<String, dynamic>? params}) {
  // Validate event name
  assert(name.length <= 40, 'Event name too long');
  assert(!name.startsWith('firebase_'), 'Reserved prefix');

  FirebaseAnalytics.instance.logEvent(
    name: name,
    parameters: params?.map((k, v) => MapEntry(k, v.toString())),
  );
}

// GOOD events: business-relevant actions
trackEvent('purchase_completed', params: {'amount': 29.99, 'currency': 'USD'});
trackEvent('feature_used', params: {'feature': 'dark_mode'});
trackEvent('onboarding_step', params: {'step': 3, 'total': 5});

// BAD events: too granular, too frequent
trackEvent('button_tapped');           // Which button? Why does it matter?
trackEvent('screen_scrolled');         // Too noisy, no actionable insight
trackEvent('widget_rebuilt');          // Internal detail, not user behavior
```

### Performance-Conscious Analytics
- **Batch events** — Firebase Analytics batches automatically (sends every ~1 hour or on app background)
- **Don't block UI** — fire-and-forget, never `await` analytics calls in the render path
- **Limit custom parameters** — max 25 custom parameters per event (Firebase limit)
- **Use predefined events** when possible — `logPurchase()`, `logLogin()`, `logSearch()` have built-in reports
- **Sample high-frequency events** — if tracking scroll position, sample every 10th event, not every frame
- **Disable in debug** — avoid polluting production analytics with development data:
  ```dart
  await FirebaseAnalytics.instance.setAnalyticsCollectionEnabled(!kDebugMode);
  ```

---

## 7. Production Debugging

### Remote Debugging Strategies

#### Feature Flags for Debug Mode
```dart
// Enable verbose logging for specific users via Remote Config
final remoteConfig = FirebaseRemoteConfig.instance;
final debugUsers = remoteConfig.getString('debug_user_ids').split(',');
final isDebugUser = debugUsers.contains(currentUser.id);

if (isDebugUser) {
  AppLogger.setLevel(Level.debug); // Verbose logging for this user
  _enableDiagnosticMode();
}
```

#### Breadcrumb Trail
```dart
// Leave a trail of breadcrumbs for post-crash analysis
class BreadcrumbLogger {
  static final _breadcrumbs = Queue<String>();
  static const _maxBreadcrumbs = 50;

  static void add(String action) {
    final timestamp = DateTime.now().toIso8601String();
    _breadcrumbs.addLast('$timestamp: $action');
    if (_breadcrumbs.length > _maxBreadcrumbs) {
      _breadcrumbs.removeFirst();
    }

    // Also add to Crashlytics/Sentry
    FirebaseCrashlytics.instance.log(action);
  }

  static List<String> getRecent() => _breadcrumbs.toList();
}

// Usage throughout the app
BreadcrumbLogger.add('Opened product detail: $productId');
BreadcrumbLogger.add('Added to cart');
BreadcrumbLogger.add('Started checkout');
BreadcrumbLogger.add('Payment method selected: credit_card');
```

#### Device Diagnostic Report
```dart
// Collect device info for bug reports
Future<Map<String, String>> getDeviceDiagnostics() async {
  final deviceInfo = DeviceInfoPlugin();
  final packageInfo = await PackageInfo.fromPlatform();
  final connectivity = await Connectivity().checkConnectivity();

  return {
    'appVersion': packageInfo.version,
    'buildNumber': packageInfo.buildNumber,
    'platform': Platform.operatingSystem,
    'osVersion': Platform.operatingSystemVersion,
    'dartVersion': Platform.version,
    'connectivity': connectivity.toString(),
    'locale': Platform.localeName,
    'timezone': DateTime.now().timeZoneName,
    if (Platform.isAndroid) ...await _getAndroidInfo(deviceInfo),
    if (Platform.isIOS) ...await _getIosInfo(deviceInfo),
  };
}
```

---

## 8. Anti-Pattern Checklist

Scan the codebase for these common observability anti-patterns:

**Logging:**
- [ ] Using `print()` or `debugPrint()` in production code
- [ ] No structured logging — raw strings with no severity, no context
- [ ] Logging PII (tokens, passwords, emails, phone numbers)
- [ ] No per-screen or per-feature log tagging — can't filter logs by area
- [ ] `LogInterceptor` enabled in release builds (leaks API responses to console)

**Crash Reporting:**
- [ ] No crash reporting integration (Crashlytics or Sentry)
- [ ] Not capturing async errors (`PlatformDispatcher.instance.onError` not set)
- [ ] Debug symbols not uploaded — obfuscated stack traces are unreadable
- [ ] No user context on crash reports — can't correlate crashes with user actions
- [ ] No breadcrumbs — crash report has no context about what led to the crash
- [ ] Crash reporting enabled in debug mode — noisy, pollutes production data

**Performance Monitoring:**
- [ ] No API latency tracking — no visibility into slow endpoints
- [ ] No custom traces on critical user flows (startup, checkout, search)
- [ ] No screen load time measurement
- [ ] No cache hit rate tracking — can't tell if caching is effective
- [ ] Average-only metrics — not tracking p95/p99 which reveal worst-case experience

**Alerting:**
- [ ] No error budget defined — no objective threshold for "too many errors"
- [ ] No alerts on crash spikes or error rate increases
- [ ] No incident response playbook — ad-hoc debugging when things break

**Analytics:**
- [ ] Tracking too many events — noise drowns out signal
- [ ] Awaiting analytics calls in the render path — blocks UI
- [ ] Analytics enabled in debug mode — pollutes production data
- [ ] No meaningful business events — only tracking generic actions
- [ ] Missing conversion funnel tracking — can't identify where users drop off
