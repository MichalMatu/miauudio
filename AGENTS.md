# Miauudio — QA workspace policy

- Reuse the existing checkout, pinned pnpm store, Gradle/Android SDK and compatible incremental builds. Use focused checks during iteration and existing release gates for the final APK/AAB.
- No per-test clones or full QA workspace archives, including on failure; no routine copies of .git, node_modules or reproducible builds.
- Keep exact source SHA, selected checks, outcome, necessary diagnostics and unique unpublished work. Remove only disposable outputs after all descendants exit and evidence is recorded.
- Preserve source audio assets and licenses, signed release APK/AAB, signing material, user data and authorized rollback state. Never clean active owner work. No extra cache/archive manager or scheduled cleanup.
