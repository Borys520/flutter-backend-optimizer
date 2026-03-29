# Build & Deploy Optimization Reference

## Table of Contents
1. App Size Reduction
2. Build Speed Optimization
3. Tree Shaking & Dead Code Elimination
4. Flavors & Environment Configuration
5. CI/CD Pipeline Optimization
6. Release Build Configuration
7. Impeller & Rendering Engine
8. Code Push & OTA Updates
9. Anti-Pattern Checklist

---

## 1. App Size Reduction

### Analyze App Size
```bash
# Generate size analysis
flutter build apk --analyze-size
flutter build ipa --analyze-size

# Output: *-code-size-analysis_*.json — open in DevTools → App Size tab
# This shows breakdown by: Dart code, native code, assets, packages
```

### Reduction Strategies

#### Assets
- **Compress images** — use WebP instead of PNG/JPEG (30-50% smaller at same quality)
- **Use vector graphics** (SVG via `flutter_svg`) instead of raster for icons and simple illustrations
- **Remove unused assets** — audit `pubspec.yaml` assets section against actual usage in code
- **Use asset variants** — provide 1x, 2x, 3x only for assets that truly need all densities. Many icons only need 2x.
- **Lazy-load large assets** — download from CDN at runtime instead of bundling (maps, large image sets)
- **Compress fonts** — subset fonts to include only used characters with `fontTools`:
  ```bash
  # Subset a font to only Latin characters + specific glyphs
  pyftsubset MyFont.ttf --output-file=MyFont-subset.ttf \
    --unicodes="U+0000-00FF,U+2000-206F"
  ```
- **Use `.otf` over `.ttf`** when possible — OTF files are typically 20-30% smaller

#### Code
- **Enable `--split-debug-info`** — moves debug symbols out of the binary (~10-15% reduction):
  ```bash
  flutter build apk --split-debug-info=build/symbols --obfuscate
  ```
- **Use `--split-per-abi`** — generates separate APKs per CPU architecture (saves ~30-40%):
  ```bash
  flutter build apk --split-per-abi
  # Produces: app-armeabi-v7a-release.apk, app-arm64-v8a-release.apk, app-x86_64-release.apk
  ```
- **Use App Bundles (AAB)** instead of APK for Play Store — Google handles per-device optimization automatically
- **Remove unused packages** — audit `pubspec.yaml`, remove anything not actively used
- **Deferred components** (Android) — load features on-demand instead of bundling everything:
  ```dart
  // Use Dart's deferred import to split code into a separate download unit
  import 'package:my_app/heavy_feature.dart' deferred as heavy_feature;

  Future<void> loadHeavyFeature() async {
    await heavy_feature.loadLibrary(); // Downloads the deferred component
    heavy_feature.showHeavyFeatureScreen();
  }
  ```

#### Native Dependencies
- **Enable R8** for Android — shrinks and obfuscates Java/Kotlin code:
  ```kotlin
  // android/app/build.gradle.kts
  android {
    buildTypes {
      release {
        isMinifyEnabled = true
        isShrinkResources = true
        proguardFiles(
          getDefaultProguardFile("proguard-android-optimize.txt"),
          "proguard-rules.pro"
        )
      }
    }
  }
  ```
- **Remove unused native permissions** — each permission declaration can pull in frameworks on iOS
- **Review transitive native dependencies** — some Flutter packages bundle large native libraries you may not need

---

## 2. Build Speed Optimization

### Local Build Speed
- **Use `--no-tree-shake-icons`** during development — icon tree-shaking is slow and only matters for release
- **Enable Gradle daemon** and configure memory:
  ```properties
  # android/gradle.properties
  org.gradle.daemon=true
  org.gradle.jvmargs=-Xmx4096m -XX:+HeapDumpOnOutOfMemoryError
  org.gradle.parallel=true
  org.gradle.caching=true
  ```
- **Use Gradle KTS** (Kotlin DSL) — better IDE support, type safety, and increasingly the default:
  ```kotlin
  // android/app/build.gradle.kts — modern syntax
  plugins {
    id("com.android.application")
    id("kotlin-android")
    id("dev.flutter.flutter-gradle-plugin")
  }
  ```
- **Upgrade Gradle and AGP** — newer versions have significant build speed improvements
- **Use `flutter build` caching** — don't run `flutter clean` before every build. Only clean when you have actual cache issues.
- **Use SSD storage** — Flutter builds are I/O heavy, HDDs are a major bottleneck

### Build Cache
- **Gradle build cache** — `org.gradle.caching=true` caches task outputs across builds
- **CocoaPods cache** — `pod cache clean --all` only when you have issues, not routinely
- **pub cache** — shared across projects, rarely needs clearing
- **build_runner cache** — use `dart run build_runner build --delete-conflicting-outputs` only when needed

### build_runner Optimization
```yaml
# build.yaml — configure build_runner for speed
targets:
  $default:
    builders:
      json_serializable:
        options:
          explicit_to_json: true
      freezed:
        options:
          from_json: true
          to_json: true
```
- **Run build_runner in parallel** — `dart run build_runner build` uses all available cores
- **Use `build_runner watch`** during development — incremental builds are much faster
- **Limit generated output** — configure `from_json`/`to_json` only for models that need it

---

## 3. Tree Shaking & Dead Code Elimination

### How It Works
Flutter automatically removes unused code in release builds. But you can help:

- **Use `const` constructors** wherever possible — enables compile-time optimization
- **Avoid `dart:mirrors`** — it prevents tree shaking entirely (and is not available in Flutter anyway)
- **Don't export everything** — use `show`/`hide` in exports to help the compiler
- **Icon tree shaking** — enabled by default in release, removes unused Material/Cupertino icons:
  ```bash
  # Verify it's working (check size reduction in output)
  flutter build apk --tree-shake-icons
  ```

### Conditional Imports
```dart
// Platform-specific implementations without importing unused code
import 'stub.dart'
  if (dart.library.io) 'mobile.dart'
  if (dart.library.js_interop) 'web.dart';
```

### Package Audit
```bash
# Check what's actually used
flutter pub deps --style=compact

# Look for transitive dependencies pulling in heavy packages
flutter pub deps --no-dev

# Check for outdated packages
flutter pub outdated
```
- Review each dependency — do you use enough of it to justify the size?
- Consider lighter alternatives (e.g., `http` instead of `dio` if you don't need interceptors)
- Check for packages that bundle native code you don't need
- **Use `dart_dependency_validator`** to find unused dependencies automatically:
  ```bash
  dart run dependency_validator
  ```

---

## 4. Flavors & Environment Configuration

### Multi-Flavor Setup
```dart
// Use --dart-define for compile-time constants
// flutter build apk --dart-define=ENV=production

class AppConfig {
  static const String environment = String.fromEnvironment('ENV', defaultValue: 'development');
  static const String apiBaseUrl = String.fromEnvironment('API_URL');
  static const bool enableAnalytics = bool.fromEnvironment('ENABLE_ANALYTICS');
}
```

### dart-define-from-file (Recommended)
```bash
# Use a JSON file for multiple variables
flutter build apk --dart-define-from-file=config/production.json
```
```json
// config/production.json
{
  "ENV": "production",
  "API_URL": "https://api.example.com",
  "ENABLE_ANALYTICS": "true",
  "SENTRY_DSN": "https://..."
}
```
- Keep flavor configs in version control (but `.gitignore` files containing secrets)
- Use different app IDs per flavor to install them side-by-side
- Use different Firebase projects per environment to isolate data and costs

### Benefits for Optimization
- **Exclude debug tools from release** — use flavor-based conditional compilation
- **Different API endpoints** — no runtime switch logic needed
- **Feature flags at compile time** — dead code elimination removes disabled features entirely
- **Separate Firebase projects** per environment — isolate production data/costs
- **Strip logging** — disable verbose logging in production at compile time

---

## 5. CI/CD Pipeline Optimization

### Build Time Reduction
```yaml
# GitHub Actions example with comprehensive caching
- uses: actions/cache@v4
  with:
    path: |
      ~/.pub-cache
      ~/.gradle/caches
      ~/.gradle/wrapper
      ios/Pods
      build/
    key: ${{ runner.os }}-flutter-${{ hashFiles('pubspec.lock', 'android/build.gradle.kts', 'ios/Podfile.lock') }}
    restore-keys: |
      ${{ runner.os }}-flutter-
```

### Efficient CI Workflows
```yaml
# Only build what changed — skip CI for docs-only changes
on:
  push:
    paths:
      - 'lib/**'
      - 'test/**'
      - 'pubspec.*'
      - 'android/**'
      - 'ios/**'
      - '.github/workflows/**'
    paths-ignore:
      - '**.md'
      - 'docs/**'
```

### Parallel Jobs
```yaml
# Run independent jobs in parallel
jobs:
  analyze:
    runs-on: ubuntu-latest
    steps:
      - uses: subosito/flutter-action@v2
      - run: flutter analyze
      - run: dart format --set-exit-if-changed lib/

  test:
    runs-on: ubuntu-latest
    steps:
      - uses: subosito/flutter-action@v2
      - run: flutter test --coverage

  build-android:
    needs: [analyze, test]  # Only build if lint + tests pass
    runs-on: ubuntu-latest
    steps:
      - uses: subosito/flutter-action@v2
      - run: flutter build appbundle --release

  build-ios:
    needs: [analyze, test]
    runs-on: macos-latest
    steps:
      - uses: subosito/flutter-action@v2
      - run: flutter build ipa --release --export-options-plist=ios/ExportOptions.plist
```

### Test Optimization in CI
- **Run unit tests first** (fastest) → widget tests → integration tests (slowest)
- **Fail fast** — stop pipeline on first failure
- **Use test sharding** for large test suites — split across parallel runners:
  ```bash
  # Shard 1 of 3
  flutter test --total-shards=3 --shard-index=0
  ```
- **Cache golden test images** — regenerating baselines is expensive
- **Use Fastlane** for iOS/Android build automation — handles signing, screenshots, uploads

### Artifact Management
- **Upload only release artifacts** — don't store debug builds in CI
- **Use artifact expiration** — auto-delete old builds after 30-90 days
- **Symbol upload** — upload debug symbols to Crashlytics/Sentry automatically in CI:
  ```bash
  # Crashlytics symbol upload
  firebase crashlytics:symbols:upload --app=YOUR_APP_ID build/symbols/
  ```
- **Build number automation** — derive from CI build number or git commit count

---

## 6. Release Build Configuration

### Android Release Checklist
```kotlin
// android/app/build.gradle.kts
android {
    buildTypes {
        release {
            signingConfig = signingConfigs.getByName("release")
            isMinifyEnabled = true           // R8 code shrinking
            isShrinkResources = true         // Remove unused resources
            ndk {
                debugSymbolLevel = "FULL"    // For crash reporting
            }
        }
    }

    // Enable multidex only if needed (>64K methods)
    defaultConfig {
        multiDexEnabled = true  // Remove if under 64K method limit
    }
}
```

### iOS Release Checklist
- Set **deployment target** to minimum supported iOS version — lower targets pull in compatibility code
- Enable **App Thinning** in Xcode — generates device-specific variants
- Use **`--export-options-plist`** for consistent archive settings
- **Strip Swift symbols** — enabled by default in Xcode 15+

### Full Release Build Command
```bash
# Android — full optimized release
flutter build appbundle \
  --release \
  --split-debug-info=build/symbols \
  --obfuscate \
  --tree-shake-icons \
  --dart-define-from-file=config/production.json

# iOS — full optimized release
flutter build ipa \
  --release \
  --split-debug-info=build/symbols \
  --obfuscate \
  --tree-shake-icons \
  --dart-define-from-file=config/production.json \
  --export-options-plist=ios/ExportOptions.plist

# Android APK (for testing, not store) — split per ABI
flutter build apk \
  --release \
  --split-per-abi \
  --split-debug-info=build/symbols \
  --obfuscate
```

---

## 7. Impeller & Rendering Engine

### What Is Impeller
Impeller is Flutter's new rendering engine, replacing Skia. It pre-compiles shaders at build time, eliminating shader compilation jank (the "first-frame stutter" problem).

### Status
- **iOS:** Default since Flutter 3.16 (stable). No action needed.
- **Android:** Default since Flutter 3.22 (stable) on supported devices. Vulkan-capable devices use Impeller; others fall back to Skia.
- **Web/Desktop:** Still uses Skia or CanvasKit.

### Performance Implications
- **Eliminates shader jank** — no more first-frame stutter on animations
- **More predictable frame times** — less variance in rendering performance
- **Better for complex UIs** — particularly custom painting and complex animations
- **Memory usage** — may differ from Skia; profile on target devices

### What to Check
- **Test on real devices** — Impeller behaves differently than Skia for some edge cases
- **Custom shaders** — if using `FragmentProgram`, verify compatibility
- **Performance regression** — if you see regressions, report at github.com/flutter/flutter and optionally disable:
  ```bash
  # Disable Impeller on Android (if needed)
  flutter run --no-enable-impeller
  ```
- **Remove old shader warmup code** — `ShaderWarmUp` class is unnecessary with Impeller

---

## 8. Code Push & OTA Updates

### Shorebird (Recommended for Flutter)
- Patch Dart code without App Store review — reduces release cycle from days to minutes
- Only patches Dart code, not native code or assets
- Monitor patch adoption rate and rollback if needed
- Integrates with CI/CD for automated patch deployment

### When to Use Code Push
- **Critical bug fixes** — patch immediately instead of waiting for store review
- **A/B testing** — push different variants to different user segments
- **Feature flags** — enable/disable features server-side
- **NOT for:** large feature changes, native code changes, asset changes, architectural changes

### Remote Config (Firebase)
```dart
final remoteConfig = FirebaseRemoteConfig.instance;
await remoteConfig.setConfigSettings(RemoteConfigSettings(
  fetchTimeout: const Duration(seconds: 10),
  minimumFetchInterval: const Duration(hours: 12), // Don't fetch too often
));
await remoteConfig.setDefaults({
  'feature_new_checkout': false,
  'max_upload_size_mb': 10,
  'api_timeout_seconds': 15,
});

// Fetch and activate
await remoteConfig.fetchAndActivate();
final isNewCheckout = remoteConfig.getBool('feature_new_checkout');
```
- Use for non-code changes: feature flags, API endpoints, thresholds, experiment configs
- Cache remote config values — don't fetch on every app start
- Set reasonable fetch intervals (12 hours default, shorter for critical flags)
- **Always have sensible defaults** in case fetch fails — the app must work without Remote Config

---

## 9. Anti-Pattern Checklist

Scan the codebase for these common build/deploy anti-patterns:

**App Size:**
- [ ] Not using `--split-per-abi` for Android or not using AAB for Play Store
- [ ] Not using `--split-debug-info` and `--obfuscate` for release
- [ ] Missing R8 configuration (`isMinifyEnabled = false` in release)
- [ ] Bundling large assets that could be downloaded on-demand
- [ ] PNG images where WebP would suffice
- [ ] Unused packages still in `pubspec.yaml`
- [ ] Uncompressed/unsubsetted custom fonts bundled in the app
- [ ] Full font families bundled when only 1-2 weights are used

**Build Speed:**
- [ ] Running `flutter clean` before every CI build (destroys cache)
- [ ] No Gradle caching configured (`org.gradle.caching=false` or missing)
- [ ] No CI dependency caching — full rebuild from scratch every time
- [ ] Sequential CI steps that could run in parallel
- [ ] Still using Groovy `build.gradle` when KTS would provide better maintainability

**Release Configuration:**
- [ ] Debug logging and dev tools included in release builds
- [ ] Missing flavor/environment separation (debug API URL in production)
- [ ] Not uploading debug symbols to crash reporting service
- [ ] No build number automation — manual version bumping
- [ ] `ShaderWarmUp` code still present (unnecessary with Impeller)

**Deployment:**
- [ ] Not using App Bundles (AAB) for Play Store distribution
- [ ] No `--export-options-plist` for iOS — inconsistent archive settings
- [ ] No automated CI/CD — manual builds and uploads
- [ ] No code push strategy for critical hotfixes
