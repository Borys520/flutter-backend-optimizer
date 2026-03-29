# Documentation & Package Links Reference

This file provides live-checkable URLs for Flutter documentation and key packages.
When optimizing, Claude Code should fetch these links to verify current versions,
check changelogs for breaking changes, and reference official documentation.

---

## Flutter Official Documentation

### Performance
| Topic | URL |
|-------|-----|
| Performance overview | https://docs.flutter.dev/perf |
| Performance best practices | https://docs.flutter.dev/perf/best-practices |
| Rendering performance | https://docs.flutter.dev/perf/rendering-performance |
| App size analysis | https://docs.flutter.dev/perf/app-size |
| Deferred components | https://docs.flutter.dev/perf/deferred-components |
| Shader compilation jank | https://docs.flutter.dev/perf/shader |
| Impeller rendering engine | https://docs.flutter.dev/perf/impeller |

### Networking & Data
| Topic | URL |
|-------|-----|
| Networking overview | https://docs.flutter.dev/data-and-backend/networking |
| Networking & data (FWE) | https://docs.flutter.dev/get-started/fwe/networking |
| Networking cookbook | https://docs.flutter.dev/cookbook/networking |
| JSON serialization | https://docs.flutter.dev/data-and-backend/serialization/json |
| Firebase integration | https://docs.flutter.dev/data-and-backend/firebase |
| Background parsing | https://docs.flutter.dev/cookbook/networking/background-parsing |

### Security & Deployment
| Topic | URL |
|-------|-----|
| Security overview | https://docs.flutter.dev/security |
| Security false positives | https://docs.flutter.dev/reference/security-false-positives |
| Obfuscate Dart code | https://docs.flutter.dev/deployment/obfuscate |
| Build and release Android | https://docs.flutter.dev/deployment/android |
| Build and release iOS | https://docs.flutter.dev/deployment/ios |
| Flavors / build variants | https://docs.flutter.dev/deployment/flavors |

### DevTools
| Topic | URL |
|-------|-----|
| DevTools overview | https://docs.flutter.dev/tools/devtools |
| Performance view | https://docs.flutter.dev/tools/devtools/performance |
| Memory view | https://docs.flutter.dev/tools/devtools/memory |
| Network view | https://docs.flutter.dev/tools/devtools/network |
| CPU profiler | https://docs.flutter.dev/tools/devtools/cpu-profiler |
| App size tool | https://docs.flutter.dev/tools/devtools/app-size |

### Concurrency & Isolates
| Topic | URL |
|-------|-----|
| Concurrency in Dart | https://dart.dev/language/concurrency |
| Isolates | https://dart.dev/language/isolates |
| Records & Patterns | https://dart.dev/language/records |
| Sealed classes | https://dart.dev/language/class-modifiers#sealed |

---

## Key Packages — pub.dev Links

When optimizing, check these links to verify the user's app is on the latest version
and review changelogs for relevant performance/security improvements.

**Always check the latest version** — don't hardcode version numbers in recommendations.
Instead, fetch the pub.dev page or recommend the user run `flutter pub outdated`.

### Network & HTTP
| Package | pub.dev | Changelog |
|---------|---------|-----------|
| dio | https://pub.dev/packages/dio | https://pub.dev/packages/dio/changelog |
| http | https://pub.dev/packages/http | https://pub.dev/packages/http/changelog |
| dio_cache_interceptor | https://pub.dev/packages/dio_cache_interceptor | https://pub.dev/packages/dio_cache_interceptor/changelog |
| dio_http2_adapter | https://pub.dev/packages/dio_http2_adapter | https://pub.dev/packages/dio_http2_adapter/changelog |
| connectivity_plus | https://pub.dev/packages/connectivity_plus | https://pub.dev/packages/connectivity_plus/changelog |
| cached_network_image | https://pub.dev/packages/cached_network_image | https://pub.dev/packages/cached_network_image/changelog |
| graphql_flutter | https://pub.dev/packages/graphql_flutter | https://pub.dev/packages/graphql_flutter/changelog |
| ferry | https://pub.dev/packages/ferry | https://pub.dev/packages/ferry/changelog |
| web_socket_channel | https://pub.dev/packages/web_socket_channel | https://pub.dev/packages/web_socket_channel/changelog |

### Firebase
| Package | pub.dev | Changelog |
|---------|---------|-----------|
| firebase_core | https://pub.dev/packages/firebase_core | https://pub.dev/packages/firebase_core/changelog |
| cloud_firestore | https://pub.dev/packages/cloud_firestore | https://pub.dev/packages/cloud_firestore/changelog |
| firebase_auth | https://pub.dev/packages/firebase_auth | https://pub.dev/packages/firebase_auth/changelog |
| firebase_messaging | https://pub.dev/packages/firebase_messaging | https://pub.dev/packages/firebase_messaging/changelog |
| firebase_storage | https://pub.dev/packages/firebase_storage | https://pub.dev/packages/firebase_storage/changelog |
| firebase_analytics | https://pub.dev/packages/firebase_analytics | https://pub.dev/packages/firebase_analytics/changelog |
| firebase_crashlytics | https://pub.dev/packages/firebase_crashlytics | https://pub.dev/packages/firebase_crashlytics/changelog |
| firebase_remote_config | https://pub.dev/packages/firebase_remote_config | https://pub.dev/packages/firebase_remote_config/changelog |
| firebase_app_check | https://pub.dev/packages/firebase_app_check | https://pub.dev/packages/firebase_app_check/changelog |
| firebase_performance | https://pub.dev/packages/firebase_performance | https://pub.dev/packages/firebase_performance/changelog |

### Serialization & Code Generation
| Package | pub.dev | Changelog |
|---------|---------|-----------|
| json_serializable | https://pub.dev/packages/json_serializable | https://pub.dev/packages/json_serializable/changelog |
| json_annotation | https://pub.dev/packages/json_annotation | https://pub.dev/packages/json_annotation/changelog |
| freezed | https://pub.dev/packages/freezed | https://pub.dev/packages/freezed/changelog |
| freezed_annotation | https://pub.dev/packages/freezed_annotation | https://pub.dev/packages/freezed_annotation/changelog |
| build_runner | https://pub.dev/packages/build_runner | https://pub.dev/packages/build_runner/changelog |
| pigeon | https://pub.dev/packages/pigeon | https://pub.dev/packages/pigeon/changelog |

### Local Storage & Database
| Package | pub.dev | Changelog |
|---------|---------|-----------|
| drift | https://pub.dev/packages/drift | https://pub.dev/packages/drift/changelog |
| sqlite3_flutter_libs | https://pub.dev/packages/sqlite3_flutter_libs | https://pub.dev/packages/sqlite3_flutter_libs/changelog |
| sqlcipher_flutter_libs | https://pub.dev/packages/sqlcipher_flutter_libs | https://pub.dev/packages/sqlcipher_flutter_libs/changelog |
| hive | https://pub.dev/packages/hive | https://pub.dev/packages/hive/changelog |
| hive_flutter | https://pub.dev/packages/hive_flutter | https://pub.dev/packages/hive_flutter/changelog |
| isar | https://pub.dev/packages/isar | https://pub.dev/packages/isar/changelog |
| shared_preferences | https://pub.dev/packages/shared_preferences | https://pub.dev/packages/shared_preferences/changelog |
| sqflite | https://pub.dev/packages/sqflite | https://pub.dev/packages/sqflite/changelog |

### Background Processing
| Package | pub.dev | Changelog |
|---------|---------|-----------|
| workmanager | https://pub.dev/packages/workmanager | https://pub.dev/packages/workmanager/changelog |
| flutter_background_service | https://pub.dev/packages/flutter_background_service | https://pub.dev/packages/flutter_background_service/changelog |
| flutter_local_notifications | https://pub.dev/packages/flutter_local_notifications | https://pub.dev/packages/flutter_local_notifications/changelog |

### Security
| Package | pub.dev | Changelog |
|---------|---------|-----------|
| flutter_secure_storage | https://pub.dev/packages/flutter_secure_storage | https://pub.dev/packages/flutter_secure_storage/changelog |
| freerasp | https://pub.dev/packages/freerasp | https://pub.dev/packages/freerasp/changelog |
| local_auth | https://pub.dev/packages/local_auth | https://pub.dev/packages/local_auth/changelog |
| envied | https://pub.dev/packages/envied | https://pub.dev/packages/envied/changelog |
| flutter_dotenv | https://pub.dev/packages/flutter_dotenv | https://pub.dev/packages/flutter_dotenv/changelog |
| pointycastle | https://pub.dev/packages/pointycastle | https://pub.dev/packages/pointycastle/changelog |
| firebase_app_check | https://pub.dev/packages/firebase_app_check | https://pub.dev/packages/firebase_app_check/changelog |
| play_integrity | https://pub.dev/packages/play_integrity | https://pub.dev/packages/play_integrity/changelog |

### Observability & Crash Reporting
| Package | pub.dev | Changelog |
|---------|---------|-----------|
| firebase_crashlytics | https://pub.dev/packages/firebase_crashlytics | https://pub.dev/packages/firebase_crashlytics/changelog |
| sentry_flutter | https://pub.dev/packages/sentry_flutter | https://pub.dev/packages/sentry_flutter/changelog |
| firebase_performance | https://pub.dev/packages/firebase_performance | https://pub.dev/packages/firebase_performance/changelog |
| firebase_analytics | https://pub.dev/packages/firebase_analytics | https://pub.dev/packages/firebase_analytics/changelog |
| logger | https://pub.dev/packages/logger | https://pub.dev/packages/logger/changelog |
| device_info_plus | https://pub.dev/packages/device_info_plus | https://pub.dev/packages/device_info_plus/changelog |
| package_info_plus | https://pub.dev/packages/package_info_plus | https://pub.dev/packages/package_info_plus/changelog |

### Image Optimization
| Package | pub.dev | Changelog |
|---------|---------|-----------|
| cached_network_image | https://pub.dev/packages/cached_network_image | https://pub.dev/packages/cached_network_image/changelog |
| flutter_image_compress | https://pub.dev/packages/flutter_image_compress | https://pub.dev/packages/flutter_image_compress/changelog |
| flutter_svg | https://pub.dev/packages/flutter_svg | https://pub.dev/packages/flutter_svg/changelog |

### State Management (Performance Impact)
| Package | pub.dev | Changelog |
|---------|---------|-----------|
| riverpod | https://pub.dev/packages/riverpod | https://pub.dev/packages/riverpod/changelog |
| flutter_riverpod | https://pub.dev/packages/flutter_riverpod | https://pub.dev/packages/flutter_riverpod/changelog |
| flutter_bloc | https://pub.dev/packages/flutter_bloc | https://pub.dev/packages/flutter_bloc/changelog |
| provider | https://pub.dev/packages/provider | https://pub.dev/packages/provider/changelog |

### Build & Deploy
| Package | pub.dev | Changelog |
|---------|---------|-----------|
| shorebird_code_push | https://pub.dev/packages/shorebird_code_push | https://pub.dev/packages/shorebird_code_push/changelog |

### Utilities
| Package | pub.dev | Changelog |
|---------|---------|-----------|
| battery_plus | https://pub.dev/packages/battery_plus | https://pub.dev/packages/battery_plus/changelog |
| dependency_validator | https://pub.dev/packages/dependency_validator | https://pub.dev/packages/dependency_validator/changelog |

---

## External Security Resources

| Resource | URL |
|----------|-----|
| OWASP Mobile Top 10 (2024) | https://owasp.org/www-project-mobile-top-10/ |
| OWASP MASVS | https://mas.owasp.org/MASVS/ |
| OWASP Top 10 for Flutter (Talsec) | https://docs.talsec.app/appsec-articles |
| freeRASP documentation | https://docs.talsec.app |
| Firebase Security Rules docs | https://firebase.google.com/docs/rules |
| Google Play Integrity API | https://developer.android.com/google/play/integrity |
| Apple App Attest | https://developer.apple.com/documentation/devicecheck/establishing-your-app-s-integrity |
| Shorebird (code push) docs | https://docs.shorebird.dev |
| Firestore Data Bundles | https://firebase.google.com/docs/firestore/bundles |
| drift documentation | https://drift.simonbinder.eu/docs/ |

---

## How to Use These Links

When the skill activates, Claude Code should:

1. **Check package versions**: Fetch the pub.dev page to compare the user's `pubspec.yaml`
   version against the latest available version. Don't hardcode version numbers — always check live.

2. **Review changelogs**: Fetch the changelog page to identify breaking changes, security fixes,
   or performance improvements the user may have missed.

3. **Reference documentation**: When suggesting a specific optimization, link to the relevant
   Flutter docs page so the user can dive deeper.

4. **Verify security advisories**: Check package pages for known vulnerabilities or deprecation
   notices.

5. **Check package health**: Look at pub.dev scores, last publish date, and GitHub activity
   to assess whether a package is actively maintained.

Example workflow:
```
User: "Optimize my app's network layer"
Claude Code:
  1. Read references/network.md for optimization patterns
  2. Read references/docs-and-packages.md for relevant packages
  3. Fetch https://pub.dev/packages/dio/changelog to check latest version
  4. Fetch https://pub.dev/packages/connectivity_plus/changelog for updates
  5. Compare against user's pubspec.yaml
  6. Apply optimizations with version-aware recommendations
```
