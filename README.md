# CodeAtlas for Android

[Download CodeAtlas 2.3 for Android](https://github.com/mohitnexus-bytes/CodeAtlas-Android/releases/download/v2.3/CodeAtlas.apk)

Android 8.0 or newer with an updated Android System WebView. This release uses the same development signing certificate as 2.1.

The 2.3 build keeps the last complete scan and one previous revision. Choose **Resume** in the saved repository list to reopen an unfinished scan, or **Backup** to inspect the previous version. Review selections are specific to a commit. In **Storage and updates**, choose a 6, 12 or 24 million character budget, remove an open snapshot or check GitHub for a release. Larger budgets use more memory. The active index is held in memory.

Open a source file to explore connections, type-only imports and calls. For modified files with a saved baseline, **Compare versions** shows the first 1,000 lines side by side by line number. An insertion or deletion can make later unchanged lines appear modified. Pause before switching repositories to save the latest scan progress. Root TypeScript and JavaScript configuration aliases and simple shadowed parameters are supported. Dynamic calls and complex module configurations remain estimates.

The search coverage indicator shows how many eligible files have loaded. Unloaded files can still appear by filename. Opening an additional file in a saved revision preserves a separate in-progress scan. Concurrent reads of one file share a download.

Paste a public GitHub URL and tap **Analyze**. The app downloads eligible files directly from GitHub while the workspace is open. Watch the progress count, pause to save data or resume a saved project. Unchanged files are reused by Git blob ID. New files and refreshes require internet. GitHub limits, storage quotas and incomplete trees can limit results.

- **Files** searches listed paths and loaded text. Open a file for imports, affected files and estimated JS/TS call sites.
- **Review** lets you select multiple paths, trace the possible impact of a change, inspect branch counts and cycles, and compare file lists across the last two scanned revisions.
- **Saved** holds bookmarks and recent files. Use the repository dropdown to reopen offline snapshots.
- **Guide** suggests entry points and frequently imported files.

The phone lists up to 20,000 paths and indexes selected text formats up to 160 KB each with a default six million character budget. Only loaded code contributes import edges. JS/TS analysis uses TypeScript syntax trees and relative paths. Python support covers simple imports. Runtime behavior, aliases and dynamic dispatch may differ. Advanced server mode remains optional.

SHA-256 · E4C78FAC9B61E159B959D31216CEE6809743CC7EA7B8BC64C09BBB7FF62CD80D
