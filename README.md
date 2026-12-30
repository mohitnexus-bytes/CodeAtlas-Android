# CodeAtlas for Android

[Download CodeAtlas 2.1 for Android](https://github.com/mohitnexus-bytes/CodeAtlas-Android/releases/download/v2.1/CodeAtlas.apk)

Android 8+ requires an updated Android System WebView. Both builds use the local development signing key.

In 2.1, paste a public GitHub URL and tap **Analyze**. The app downloads eligible files directly from GitHub while the workspace is open. Watch the progress count, pause to save data or resume a saved project. Unchanged files are reused by Git blob ID. New files and refreshes require internet. GitHub limits, storage quotas and incomplete trees can limit results.

- **Files** searches listed paths and loaded text. Open a file for imports, affected files and estimated JS/TS call sites.
- **Review** lets you select multiple paths, trace the possible impact of a change, inspect branch counts and cycles, and compare file lists across the last two scanned revisions.
- **Saved** holds bookmarks and recent files. Use the repository dropdown to reopen offline snapshots.
- **Guide** suggests entry points and frequently imported files.

The phone lists up to 20,000 paths and indexes selected text formats up to 160 KB each with a six million character budget. Only loaded code contributes import edges. JS/TS analysis uses TypeScript syntax trees and relative paths. Python support covers simple imports. Runtime behavior, aliases and dynamic dispatch may differ. Advanced server mode remains optional.

SHA-256 · D8C56CCB0CA4E1004602A2A25F0D7A072CBA2E026650E9E335EBAC9D8B4F1386
