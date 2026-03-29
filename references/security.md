# Security Deep Dive Reference

## Table of Contents
1. Obfuscation & Reverse Engineering Protection
2. Secure Storage
3. Certificate Pinning & Network Security
4. Runtime Application Self-Protection (RASP)
5. Device Attestation (Play Integrity / App Attest)
6. Root/Jailbreak Detection
7. API Key & Secret Management
8. Authentication & Authorization Hardening
9. WebView Security
10. Supply Chain Security
11. Privacy Controls & Data Protection
12. Release Build Security Checklist
13. OWASP Mobile Top 10 (2024) Quick Map

---

## 1. Obfuscation & Reverse Engineering Protection

### Dart Obfuscation (Built-in)
```bash
# ALWAYS use these flags for release builds
flutter build apk --release --obfuscate --split-debug-info=./debug-info
flutter build appbundle --release --obfuscate --split-debug-info=./debug-info
flutter build ipa --release --obfuscate --split-debug-info=./debug-info
```

**What `--obfuscate` does:**
- Renames Dart symbols (classes, functions, variables) to meaningless names
- Makes decompiled code harder to read and understand
- Does NOT encrypt strings, assets, or resources
- Does NOT protect against dynamic attacks (hooking, tampering)

**What `--split-debug-info` does:**
- Separates debug symbols from the release binary
- Reduces binary size by ~10-15%
- Required for crash symbolication — upload symbols to Crashlytics/Sentry

**Limitations of built-in obfuscation:**
- Only covers Dart code — native (Java/Kotlin/Swift/ObjC) code needs separate obfuscation
- String literals remain readable in the binary
- Does not prevent Frida hooking, method swizzling, or memory dumping
- A determined attacker can still reverse-engineer the logic

### R8 for Android Native Code
```kotlin
// android/app/build.gradle.kts
android {
    buildTypes {
        release {
            isMinifyEnabled = true        // Enable R8 code shrinking
            isShrinkResources = true      // Remove unused resources
            proguardFiles(
                getDefaultProguardFile("proguard-android-optimize.txt"),
                "proguard-rules.pro"
            )
        }
    }
}
```

ProGuard rules to keep Flutter working:
```proguard
# android/app/proguard-rules.pro
# Keep all Flutter engine and plugin classes
-keep class io.flutter.** { *; }

# Keep Firebase classes if using Firebase
-keep class com.google.firebase.** { *; }
-dontwarn com.google.firebase.**

# Keep Gson/serialization if used natively
-keep class com.google.gson.** { *; }

# Keep any classes referenced via platform channels
# Add -keep rules for your own native code if needed
```

### Advanced Protection (Beyond Built-in)
- **Third-party tools**: Guardsquare (DexGuard/iXGuard), Digital.ai App Protection
- **String encryption**: Obfuscate string literals that contain API endpoints, keys, patterns
- **Control flow obfuscation**: Restructure code logic to confuse decompilers
- **Anti-debugging**: Detect and respond to attached debuggers (see RASP section)
- **Anti-tampering**: Verify binary integrity at runtime (see RASP section)

---

## 2. Secure Storage

### flutter_secure_storage (Recommended)
```dart
import 'package:flutter_secure_storage/flutter_secure_storage.dart';

final storage = FlutterSecureStorage(
  aOptions: AndroidOptions(
    keyCipherAlgorithm: KeyCipherAlgorithm.RSA_ECB_OAEPwithSHA_256andMGF1Padding,
    storageCipherAlgorithm: StorageCipherAlgorithm.AES_GCM_NoPadding,
  ),
  iOptions: IOSOptions(
    accessibility: KeychainAccessibility.first_unlock_this_device,
  ),
);

// Store securely
await storage.write(key: 'auth_token', value: token);

// Read securely
final token = await storage.read(key: 'auth_token');

// Delete
await storage.delete(key: 'auth_token');

// Delete all on logout
await storage.deleteAll();
```

**Platform backends:**
- iOS: Keychain (hardware-backed on devices with Secure Enclave)
- Android: EncryptedSharedPreferences with Google Tink (min SDK 23)

**Critical configuration:**
- Disable Google Drive backup for Android to prevent key-related exceptions:
  ```xml
  <!-- android/app/src/main/AndroidManifest.xml -->
  <application android:allowBackup="false" ... >
  ```
- Use `KeychainAccessibility.first_unlock_this_device` on iOS (data stays on device, not iCloud)
- Never store unencrypted tokens in SharedPreferences or UserDefaults
- Consider biometric gating for high-sensitivity data:
  ```dart
  AndroidOptions.biometric(
    enforceBiometrics: true,
    biometricPromptTitle: 'Authenticate to access data',
  )
  ```

### What NOT to Store on Device
- Full credit card numbers (use tokenization)
- Raw passwords (store server-side, use tokens)
- Production API secrets (fetch from backend at runtime)
- Private encryption keys (use platform keystore directly)
- PII that isn't required for offline use

### Encrypted Local Databases
- **sqflite_sqlcipher**: SQLCipher-encrypted SQLite for structured data
- **Hive**: Lightweight, with AES encryption option for boxes
- **drift**: Type-safe SQL with optional encryption via SQLCipher
- See `references/database.md` for detailed database optimization

---

## 3. Certificate Pinning & Network Security

### Why Pin Certificates
Even with HTTPS/TLS, a MITM attack is possible if:
- User installs a rogue CA certificate
- Device is on a compromised network with SSL interception
- Corporate proxy intercepts and re-signs traffic
- Attacker compromises a trusted CA

### Implementation with Dio + SecurityContext
```dart
import 'dart:io';

// Pin using the server's public key or certificate
SecurityContext createSecurityContext() {
  final context = SecurityContext(withTrustedRoots: false);
  // Load your pinned certificate
  context.setTrustedCertificatesBytes(yourCertBytes);
  return context;
}

final httpClient = HttpClient(context: createSecurityContext());
final adapter = IOHttpClientAdapter(createHttpClient: () => httpClient);
final dio = Dio()..httpClientAdapter = adapter;
```

### Android Network Security Config
```xml
<!-- android/app/src/main/res/xml/network_security_config.xml -->
<network-security-config>
    <!-- Block all cleartext (HTTP) traffic -->
    <base-config cleartextTrafficPermitted="false">
        <trust-anchors>
            <certificates src="system" />
        </trust-anchors>
    </base-config>

    <!-- Pin certificates for your API domain -->
    <domain-config>
        <domain includeSubdomains="true">api.yourdomain.com</domain>
        <pin-set expiration="2028-01-01">
            <!-- Always include primary + backup pin -->
            <pin digest="SHA-256">YOUR_PRIMARY_PIN_HASH=</pin>
            <pin digest="SHA-256">YOUR_BACKUP_PIN_HASH=</pin>
        </pin-set>
    </domain-config>

    <!-- Allow debug traffic only in debug builds -->
    <debug-overrides>
        <trust-anchors>
            <certificates src="user" />
        </trust-anchors>
    </debug-overrides>
</network-security-config>
```

```xml
<!-- Reference in AndroidManifest.xml -->
<application
    android:networkSecurityConfig="@xml/network_security_config"
    ... >
```

### iOS App Transport Security
```xml
<!-- ios/Runner/Info.plist -->
<key>NSAppTransportSecurity</key>
<dict>
    <key>NSAllowsArbitraryLoads</key>
    <false/>
    <!-- If you need exceptions for specific domains: -->
    <!-- <key>NSExceptionDomains</key>
    <dict>
        <key>legacy-api.example.com</key>
        <dict>
            <key>NSExceptionMinimumTLSVersion</key>
            <string>TLSv1.2</string>
        </dict>
    </dict> -->
</dict>
```

### Best Practices
- Always pin at least **2 certificates** (primary + backup) to avoid lockout during cert rotation
- Set expiration dates on pins and have a **rotation strategy** with advance planning
- Use **public key pinning** over certificate pinning — survives cert renewal without app update
- Block cleartext (HTTP) traffic entirely via network security config
- Test pinning on **real devices** — emulators may behave differently
- **Never** override `badCertificateCallback` to return `true` in production code
- Use the `debug-overrides` section for development only

---

## 4. Runtime Application Self-Protection (RASP)

### freeRASP by Talsec (Recommended)
```dart
import 'package:freerasp/freerasp.dart';

void main() async {
  WidgetsFlutterBinding.ensureInitialized();

  final config = TalsecConfig(
    androidConfig: AndroidConfig(
      packageName: 'com.example.app',
      signingCertHashes: ['<SHA256_HASH_OF_YOUR_SIGNING_CERT>'],
      supportedStores: ['com.android.vending'], // Play Store only
    ),
    iosConfig: IOSConfig(
      bundleId: 'com.example.app',
      teamId: '<YOUR_APPLE_TEAM_ID>',
    ),
    watcherMail: 'security@yourdomain.com',
  );

  final callbacks = TalsecCallbacks(
    onDeviceRooted: () => _handleThreat('Root/jailbreak detected'),
    onEmulatorDetected: () => _handleThreat('Emulator detected'),
    onDebuggerDetected: () => _handleThreat('Debugger attached'),
    onRepackagingDetected: () => _handleThreat('App tampered'),
    onAppIntegrity: () => _handleThreat('Integrity check failed'),
    onObfuscationIssuesDetected: () => _handleThreat('Missing obfuscation'),
    onUnofficialStoreDetected: () => _handleThreat('Sideloaded app'),
  );

  await Talsec.instance.start(config: config, callbacks: callbacks);
  runApp(MyApp());
}

void _handleThreat(String threat) {
  // GRADUATED RESPONSE — don't just crash
  // 1. Log to server for monitoring
  _reportSecurityEvent(threat);
  // 2. Restrict sensitive features (payments, personal data)
  _restrictSensitiveFeatures();
  // 3. Optionally show user-facing warning
  // DON'T reveal exactly what triggered detection — it helps bypass
}
```

**What freeRASP detects:**
- Root/jailbreak (including Magisk, Dopamine, checkra1n, unc0ver)
- Emulators and simulators
- Debugging/hooking (Frida, Xposed, Cydia Substrate, LLDB)
- App repackaging and tampering
- Missing obfuscation
- Unofficial store installation (sideloaded APKs)
- Screen capture attempts (optional)
- Malware on device (optional)

### Responding to Threats
- **Graduated response** — don't just crash immediately (helps attackers find detection points)
- Log the incident to your backend for monitoring and trend analysis
- Restrict sensitive features (payments, personal data, API access)
- Show a user-facing warning for legitimate users on rooted devices
- Force re-authentication for high-risk operations
- **Never reveal exactly what detection triggered** — generic messages only

---

## 5. Device Attestation (Play Integrity / App Attest)

### Why Device Attestation
RASP runs on-device and can be bypassed. Device attestation provides **server-verified** proof that:
- The app binary is genuine (not modified)
- The device is genuine (not an emulator)
- The OS is unmodified (not rooted/jailbroken)

### Play Integrity API (Android)
```dart
// Client-side: Request integrity token
import 'package:play_integrity/play_integrity.dart';

Future<String> getIntegrityToken() async {
  final tokenResponse = await PlayIntegrity.requestIntegrityToken(
    RequestIntegrityTokenParams(
      cloudProjectNumber: YOUR_CLOUD_PROJECT_NUMBER,
      requestHash: _generateRequestHash(requestData), // Bind to specific request
    ),
  );
  return tokenResponse.token;
}

// Send token with API request
final response = await dio.post('/api/sensitive-action', data: {
  'payload': requestData,
  'integrityToken': await getIntegrityToken(),
});
```

```javascript
// Server-side: Verify the token (Cloud Function or your backend)
const { GoogleAuth } = require('google-auth-library');

async function verifyIntegrityToken(token) {
  const auth = new GoogleAuth();
  const response = await playintegrity.decodeIntegrityToken({
    packageName: 'com.example.app',
    integrityToken: token,
  });

  const verdict = response.data.tokenPayloadExternal;
  // Check: appIntegrity, deviceIntegrity, accountDetails
  return verdict.deviceIntegrity.deviceRecognitionVerdict.includes('MEETS_DEVICE_INTEGRITY');
}
```

### App Attest (iOS)
```swift
// iOS native side (Swift) — generate attestation
import DeviceCheck

func generateAttestation(challenge: Data) async throws -> Data {
    let service = DCAppAttestService.shared
    let keyId = try await service.generateKey()
    let attestation = try await service.attestKey(keyId, clientDataHash: challenge)
    return attestation
}
```

```dart
// Flutter side — call via platform channel
final attestation = await _channel.invokeMethod<Uint8List>('getAttestation', {
  'challenge': serverChallenge,
});
// Send attestation to server for verification
```

### When to Use Device Attestation
- **High-value transactions** — payments, account changes, sensitive data access
- **Anti-abuse** — prevent bot registrations, fake reviews, reward farming
- **License enforcement** — verify the app is genuine and paid for
- **NOT for every API call** — attestation has latency and quota limits. Use for critical paths only.
- **Combine with RASP** — attestation is server-verified but episodic; RASP is continuous but client-side

---

## 6. Root/Jailbreak Detection

### Why It Matters
- Rooted/jailbroken devices bypass OS sandbox protections
- Secure storage (Keychain/Keystore) may be compromised
- Hooking frameworks (Frida) can intercept any function call
- Certificate pinning can be disabled at runtime
- Your app's binary can be modified and redistributed

### Detection Layers (Defense in Depth)
1. **Client-side (RASP)**: freeRASP for comprehensive runtime detection
2. **Server-side (Attestation)**: Play Integrity / App Attest for server-verified device state
3. **Behavioral**: Monitor for impossible patterns (e.g., response times too fast = hooked, impossible geo changes)

### Response Strategy
```dart
enum ThreatLevel { low, medium, high, critical }

void handleSecurityThreat(String threat, ThreatLevel level) {
  // Always log to server
  _securityLogger.report(threat, level);

  switch (level) {
    case ThreatLevel.low:
      // Emulator detected — log only, may be legitimate testing
      break;
    case ThreatLevel.medium:
      // Root/jailbreak — warn user, restrict some features
      _showSecurityWarning();
      _restrictFeatures(['payments']);
      break;
    case ThreatLevel.high:
      // Debugger/hooking — restrict all sensitive operations
      _restrictFeatures(['payments', 'profile', 'messages']);
      _forceReauthentication();
      break;
    case ThreatLevel.critical:
      // Repackaging/tampering — log out, clear credentials
      _forceLogout();
      _clearSecureStorage();
      break;
  }
}
```

---

## 7. API Key & Secret Management

### The Golden Rule: Never Ship Secrets in the Binary

#### What Attackers Can Extract
Even with obfuscation, a determined attacker can extract:
- Hardcoded strings (API keys, secrets, endpoints)
- Firebase config files (`google-services.json`, `GoogleService-Info.plist`)
- Assets and bundled data files
- `String.fromEnvironment()` values (compiled into the binary)

#### Secure Patterns

**Pattern 1: Server-side proxy** (Best for sensitive APIs)
```
Client → Your Backend → Third-party API
         ↑ key lives here, never on device
```
- API key never leaves your server
- You can rate-limit, audit, and revoke access server-side
- Required for: payment APIs, AI APIs, any key with billing

**Pattern 2: Build-time injection** (OK for non-critical keys)
```bash
# Use --dart-define for compile-time constants
flutter build apk --dart-define=API_KEY=$SECRET_API_KEY

# Or from file (don't commit this file to git!)
flutter build apk --dart-define-from-file=config/secrets.env
```
```dart
const apiKey = String.fromEnvironment('API_KEY');
```
- Better than hardcoding — key isn't in source code
- Still extractable from binary — use only for non-critical keys (analytics, maps)
- NEVER commit the secrets file to git

**Pattern 3: Runtime fetch** (Best for rotating secrets)
```dart
// Fetch config on app launch from your secured backend
// Combine with device attestation for high-security scenarios
final config = await api.getAppConfig(
  attestToken: await getIntegrityToken(),
);
```

**Pattern 4: Environment variables with envied**
```dart
// Generates obfuscated Dart code for env vars
@Envied(path: '.env', obfuscate: true)
abstract class Env {
  @EnviedField(varName: 'API_KEY', obfuscate: true)
  static final String apiKey = _Env.apiKey;
}
```
- Better than plain `String.fromEnvironment` — adds XOR obfuscation layer
- Still extractable by a determined attacker — defense in depth, not absolute

### Firebase-Specific
- **Restrict API keys** in Google Cloud Console → Credentials → restrict by platform, bundle ID, SHA-1
- **Enable App Check** for Firebase services — blocks unauthorized access
- **Use Firebase Security Rules** as a second line of defense
- Firebase config files contain **project IDs**, not secrets — but restrict API keys anyway
- **Enable Firebase App Check** debug provider for development, production provider for release

---

## 8. Authentication & Authorization Hardening

### Token Management
- Store tokens in `flutter_secure_storage`, never in SharedPreferences
- Implement token refresh with **short-lived access tokens** (15-30 min)
- Use **refresh token rotation** — each refresh invalidates the previous refresh token
- Handle 401 responses globally with a Dio interceptor (see `network.md`)
- Clear **all** tokens on logout (secure storage, cache, cookies, in-memory)
- **Implement token binding** — bind tokens to device ID so stolen tokens can't be used elsewhere

### Biometric Authentication
```dart
import 'package:local_auth/local_auth.dart';

final localAuth = LocalAuthentication();

// Check availability first
final canAuthenticate = await localAuth.canCheckBiometrics || await localAuth.isDeviceSupported();

if (canAuthenticate) {
  final didAuthenticate = await localAuth.authenticate(
    localizedReason: 'Please authenticate to access your account',
    options: const AuthenticationOptions(
      biometricOnly: false, // Allow PIN/pattern fallback
      stickyAuth: true,     // Keep auth valid across app lifecycle
    ),
  );
}
```

### Server-Side Essentials (Remind the Developer)
- Always validate tokens server-side — never trust client-side auth state alone
- Implement rate limiting on auth endpoints (login, register, password reset)
- Use device fingerprinting for anomaly detection
- Enforce server-side RBAC — client-side role checks are for UX, not security
- Log all auth events (login, logout, token refresh, failed attempts) for audit trail

---

## 9. WebView Security

### When WebViews Are Used
- Payment flows (Stripe, PayPal)
- OAuth login screens
- Rich content rendering (terms of service, blog posts)
- Hybrid features not yet ported to Flutter

### Security Risks
- **JavaScript injection** — malicious scripts accessing app data
- **URL manipulation** — navigating to phishing or malware sites
- **Cookie theft** — session hijacking via WebView cookies
- **File access** — WebView accessing local files

### Hardening Checklist
```dart
import 'package:webview_flutter/webview_flutter.dart';

final controller = WebViewController()
  ..setJavaScriptMode(JavaScriptMode.disabled) // Disable JS unless required
  ..setNavigationDelegate(NavigationDelegate(
    onNavigationRequest: (request) {
      // Whitelist allowed domains
      final allowed = ['yourdomain.com', 'stripe.com', 'paypal.com'];
      final host = Uri.parse(request.url).host;
      if (allowed.any((domain) => host.endsWith(domain))) {
        return NavigationDecision.navigate;
      }
      return NavigationDecision.prevent; // Block navigation to unknown domains
    },
  ));

// If JS is required, minimize the bridge surface
controller.addJavaScriptChannel(
  'AppBridge',
  onMessageReceived: (message) {
    // Validate and sanitize ALL messages from WebView
    final data = _validateAndSanitize(message.message);
    if (data != null) _handleWebViewMessage(data);
  },
);
```

### Best Practices
- **Disable JavaScript** unless absolutely required
- **Whitelist navigation domains** — prevent navigation to unknown URLs
- **Validate all JavaScript channel messages** — treat WebView input like user input
- **Don't pass tokens via URL** — use headers or secure cookies
- **Clear WebView data on logout** — cookies, cache, local storage
- **Use `SFSafariViewController` / Chrome Custom Tabs** for OAuth — more secure than in-app WebView

---

## 10. Supply Chain Security

### Dependency Auditing
```bash
# Check for outdated packages
flutter pub outdated

# Review full dependency tree
flutter pub deps --no-dev

# Check for known vulnerabilities (review advisories on pub.dev)
# There's no automated vulnerability scanner for pub.dev yet — manual review required
```

### Best Practices (OWASP M2)
- **Pin exact dependency versions** in `pubspec.lock` — commit it to git
- **Pin Flutter/Dart SDK versions** in CI:
  ```yaml
  - uses: subosito/flutter-action@v2
    with:
      flutter-version: '3.24.0'  # Pin specific version
  ```
- **Review changelogs before upgrading** — check for unexpected permission changes, new native dependencies
- **Use trusted packages** — check pub.dev scores, GitHub activity, maintainer reputation
- **Monitor for compromised packages** — subscribe to security advisories, watch package GitHub repos
- **Use reproducible builds** — same inputs should produce identical outputs
- **SBOM (Software Bill of Materials)** — maintain a list of all dependencies and their versions
- **Check transitive dependencies** — a trusted package may depend on an untrusted one

### CI/CD Security
- Never hardcode secrets in CI config files — use encrypted secrets/vaults
- Restrict CI runner permissions to minimum required
- Use signed commits and branch protection
- Scan builds with SAST tools (Semgrep, CodeQL, or `dart analyze` with custom rules)
- Verify artifact integrity with checksums
- **Use GitHub Actions' `permissions` block** to restrict token scope

---

## 11. Privacy Controls & Data Protection

### Data Minimization
- Collect only what's necessary — don't request permissions you don't need
- Use privacy-preserving analytics (aggregate, not individual tracking)
- Implement data retention policies — auto-delete old data
- Provide clear opt-out mechanisms for data collection
- **Right to deletion** — implement account and data deletion (required by App Store and Play Store)

### Screen Protection
```dart
// Prevent screenshots and screen recording of sensitive screens
// Use the native approach for reliability:

// Android: FLAG_SECURE (via platform channel or package)
// This prevents screenshots, screen recording, and app switcher preview
import 'package:flutter/services.dart';

Future<void> enableScreenProtection() async {
  await const MethodChannel('screen_protection')
      .invokeMethod('enableSecureFlag');
}

Future<void> disableScreenProtection() async {
  await const MethodChannel('screen_protection')
      .invokeMethod('disableSecureFlag');
}
```

Or use freeRASP's built-in screen capture protection.

### Background App Snapshot Protection
```dart
// When iOS takes an app snapshot for the app switcher, sensitive data can be visible
class SnapshotProtector with WidgetsBindingObserver {
  final _blurOverlay = OverlayEntry(
    builder: (_) => BackdropFilter(
      filter: ImageFilter.blur(sigmaX: 30, sigmaY: 30),
      child: const SizedBox.expand(),
    ),
  );

  @override
  void didChangeAppLifecycleState(AppLifecycleState state) {
    if (state == AppLifecycleState.inactive) {
      // Show blur overlay before snapshot is taken
      Overlay.of(navigatorKey.currentContext!)?.insert(_blurOverlay);
    } else if (state == AppLifecycleState.resumed) {
      _blurOverlay.remove();
    }
  }
}
```

### Logging Hygiene
```dart
// NEVER in production
print('User token: $token');  // Visible in logcat/console
debugPrint('Password: $pwd'); // Still logs in release!

// SAFE: Compiled out in release mode
assert(() {
  debugPrint('Debug info: $data');
  return true;
}());

// SAFE: Runtime check
if (kDebugMode) {
  print('Debug only: $data');
}

// BEST: Use a structured logger with severity levels
// See references/observability.md for details
```

- Strip all debug logging from release builds
- Never log PII (tokens, passwords, emails, phone numbers)
- Use `assert()` blocks for debug-only code — they're compiled out in release
- Audit `print()`, `debugPrint()`, `log()` usage before every release
- **Use `dart analyze` custom rules** to flag `print()` in `lib/` directories

---

## 12. Release Build Security Checklist

### Pre-Release Security Audit

**Obfuscation & Hardening:**
- [ ] `--obfuscate` and `--split-debug-info` flags used for all release builds
- [ ] R8 enabled with `isMinifyEnabled = true` and `isShrinkResources = true`
- [ ] Debug symbols uploaded to crash reporting service (Crashlytics/Sentry)
- [ ] freeRASP integrated and configured with correct package name and signing hashes

**Secrets & Storage:**
- [ ] No hardcoded API keys, tokens, or secrets in source code
- [ ] `grep -r "api_key\|secret\|password\|token" lib/` returns no sensitive values
- [ ] Sensitive data stored in flutter_secure_storage, not SharedPreferences
- [ ] Firebase API keys restricted in Google Cloud Console
- [ ] `.env` files are in `.gitignore`

**Network:**
- [ ] All traffic over HTTPS/TLS 1.2+
- [ ] `cleartextTrafficPermitted="false"` in network security config
- [ ] Certificate pinning implemented for production API endpoints
- [ ] No `badCertificateCallback` overrides that return `true` in production
- [ ] WebView navigation restricted to whitelisted domains

**Authentication:**
- [ ] Tokens stored in secure storage with appropriate accessibility settings
- [ ] Token refresh mechanism with short-lived access tokens
- [ ] All auth decisions validated server-side
- [ ] Rate limiting on auth endpoints

**Device Verification:**
- [ ] Root/jailbreak detection active (graduated response, not just crash)
- [ ] Debugger detection active
- [ ] App integrity verification active
- [ ] Device attestation (Play Integrity / App Attest) for critical operations
- [ ] Screen capture protection on sensitive screens

**Privacy & Logging:**
- [ ] No `print()` or `debugPrint()` with sensitive data in release
- [ ] `kDebugMode` or `assert()` guards on all debug logging
- [ ] Only necessary permissions requested
- [ ] App Transport Security / Network Security Config enforced
- [ ] Account/data deletion implemented (App Store / Play Store requirement)

**Supply Chain:**
- [ ] `pubspec.lock` committed to git
- [ ] `flutter pub outdated` reviewed — no packages with known vulnerabilities
- [ ] All dependency changelogs reviewed before upgrade
- [ ] CI/CD secrets stored in encrypted vault, not in config files
- [ ] Flutter SDK version pinned in CI

---

## 13. OWASP Mobile Top 10 (2024) Quick Map

| # | Risk | Flutter Impact | Key Mitigation |
|---|------|---------------|----------------|
| M1 | Improper Credential Usage | Hardcoded keys, insecure token storage | flutter_secure_storage, envied, server-side proxy |
| M2 | Inadequate Supply Chain Security | Compromised packages, untrusted deps | Pin versions, audit deps, SBOM, signed builds |
| M3 | Insecure Auth/AuthZ | Client-side auth bypass, weak tokens | Server-side validation, short-lived tokens, RBAC |
| M4 | Insufficient Input/Output Validation | Injection, XSS in WebViews | Sanitize all inputs, validate server-side, whitelist WebView domains |
| M5 | Insecure Communication | MITM, cleartext traffic | TLS 1.2+, certificate pinning, no HTTP |
| M6 | Inadequate Privacy Controls | Over-collection, leaky logs | Data minimization, log hygiene, opt-out, right to deletion |
| M7 | Insufficient Binary Protections | Reverse engineering, tampering | Obfuscation, freeRASP, integrity checks, device attestation |
| M8 | Security Misconfiguration | Debug mode in production, open permissions | Network security config, permission audit, flavor separation |
| M9 | Insecure Data Storage | Plaintext in SharedPrefs, unencrypted DB | Encrypted storage, secure DB, no backups of sensitive data |
| M10 | Insufficient Cryptography | Weak algorithms (MD5, SHA1, DES, ECB) | AES-GCM, RSA-OAEP, no hardcoded keys, use platform crypto |

### Deep-Dive Resources
- OWASP Mobile Top 10 for Flutter (Talsec series): https://docs.talsec.app/appsec-articles
- OWASP MASVS: https://mas.owasp.org/MASVS/
- Flutter Security page: https://docs.flutter.dev/security
- Flutter Obfuscation docs: https://docs.flutter.dev/deployment/obfuscate
