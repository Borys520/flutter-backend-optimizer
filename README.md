# Flutter Backend Optimizer

A Claude Code skill for systematic backend performance optimization and security hardening of Flutter mobile apps.

This skill covers everything behind the UI layer: how data flows in, how it's stored locally, how it's cached, how background work runs, how the app is built and deployed, how it's monitored in production, and how it's protected against attack.

## What It Does

When you mention slow API calls, high Firebase costs, security concerns, or anything related to backend performance in a Flutter app, this skill activates and provides deep, actionable optimization guidance with real code examples.

### Domains Covered

| Domain | What's Inside |
|--------|--------------|
| **Firebase & Firestore** | Read/write optimization, Data Bundles, Cloud Functions cold starts, cost reduction strategies, Security Rules performance, console profiling guide |
| **API & Network** | Dio configuration, request deduplication & batching, multi-layer caching (memory/disk/SWR), retry with backoff + jitter, GraphQL (APQ, normalized cache, persisted queries), WebSocket management, offline-first architecture |
| **Local Database** | drift/SQLite (WAL mode, indexes, batch ops), Hive (LazyBox, compaction), Isar (composite indexes), migration strategies, cache eviction patterns, database encryption |
| **Background Processing** | `Isolate.run()` vs `compute()` vs long-running isolates, WorkManager, FCM optimization, platform channels (Pigeon), battery/network-aware scheduling, memory leak prevention |
| **Build & Deploy** | App size reduction, Gradle KTS, Impeller, CI/CD pipelines (GitHub Actions), test sharding, Shorebird code push, full release build commands |
| **Security & Hardening** | Obfuscation + R8, freeRASP, certificate pinning, device attestation (Play Integrity / App Attest), WebView hardening, supply chain security, OWASP Mobile Top 10 mapping |
| **Observability** | Structured logging, Crashlytics/Sentry setup, Firebase Performance, custom traces, error budgets, analytics optimization, production debugging |
| **Docs & Packages** | 60+ pub.dev links with changelogs, Flutter official docs, external security resources |

### What It Does NOT Cover

This skill intentionally excludes UI-layer concerns:
- Widget rendering performance (excessive rebuilds, animation jank, shader stutter)
- UI design, theming, or navigation architecture
- State management architecture (unless it directly impacts data-layer performance)
- Widget testing or golden tests

## Installation

### Claude Code CLI

```bash
claude install-skill /path/to/flutter-backend-optimizer
```

Or add it manually by placing the folder in your Claude Code skills directory.

### Manual Setup

1. Clone this repository
2. Copy the `flutter-backend-optimizer` folder to your skills directory
3. The skill will be available in your next Claude Code session

## How It Works

The skill follows a 3-phase workflow for any optimization request:

**Phase 1 - Audit**: Identify the bottleneck domain, gather baseline metrics with concrete profiling tools, scan for anti-patterns, check package versions.

**Phase 2 - Optimize**: Apply fixes in priority order -- eliminate waste, add caching, batch and defer, parallelize, reduce payload, harden, instrument.

**Phase 3 - Validate**: Profile again against baseline, check for regressions, verify error handling, test edge cases, review observability, document the improvement.

## Trigger Examples

The skill activates when you say things like:

- "My app is slow"
- "Firebase bill is too high"
- "Optimize my API calls"
- "Is my app secure?"
- "Prepare for release"
- "My Firestore reads are too expensive"
- "Add caching to my network layer"
- "Set up crash reporting"
- "Implement certificate pinning"
- "My database queries are slow"
- "Reduce my APK size"

## File Structure

```
flutter-backend-optimizer/
  SKILL.md                          # Skill definition, workflow, quick wins checklist
  references/
    firebase.md                     # Firestore, Cloud Functions, Auth, Storage, cost reduction
    network.md                      # HTTP, caching, retry, GraphQL, WebSocket, offline-first
    database.md                     # drift, Hive, Isar, indexing, migrations, cache eviction
    background.md                   # Isolates, WorkManager, FCM, platform channels, battery
    build-deploy.md                 # App size, CI/CD, Gradle, Impeller, code push
    security.md                     # Obfuscation, RASP, pinning, attestation, OWASP
    observability.md                # Logging, crash reporting, traces, error budgets
    docs-and-packages.md            # 60+ pub.dev links, Flutter docs, external resources
```

## Key Principles

- **Measure first, optimize second.** Never guess -- profile with DevTools, Firebase console, or network inspector.
- **Cache aggressively, invalidate precisely.** Stale data is worse than slow data.
- **Fail gracefully.** Every optimization must preserve error handling and offline behavior.
- **Defense in depth.** Security is layered -- obfuscation + RASP + pinning + secure storage + server-side validation + device attestation.
- **Never trust the client.** All security-critical decisions must be validated server-side.
- **Observe everything.** You can't fix what you can't see.
- **Optimize for the p95, not the average.** The worst 5% of user experiences define your app's reputation.

## Anti-Pattern Checklists

Every reference file includes a categorized anti-pattern checklist that can be used to scan any Flutter codebase. Combined, there are **130+ items** across:

- Firebase reads, writes, Cloud Functions, general
- Network requests, caching, payload, connectivity, configuration
- Database schema, queries, performance, maintenance
- Isolates, background tasks, lifecycle, notifications
- App size, build speed, release config, deployment
- Obfuscation, secrets, network, auth, device verification, privacy, supply chain
- Logging, crash reporting, performance monitoring, alerting, analytics

## Contributing

Contributions are welcome. If you find outdated package references, incorrect code examples, or missing optimization patterns, please open an issue or PR.

When contributing:
- Keep code examples practical and production-ready
- Don't hardcode package version numbers (reference pub.dev links instead)
- Include "when to use" and "when NOT to use" guidance
- Add items to the relevant anti-pattern checklist

## License

[MIT](LICENSE)
