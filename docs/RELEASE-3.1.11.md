# SEARCH-IN 3.1.11

## Faster Installation On A New PC

- Setup no longer waits for Microsoft WebView2 to download. That preview-runtime download is optional, unchecked by default, and runs in the background if explicitly selected.
- The application files and self-contained .NET backend install without downloading an AI model or requiring internet access. Basic previews work without WebView2. Choose Enable full preview later when you want the optional Microsoft runtime.
- Standard compression replaces the maximum-compression profile to reduce extraction overhead on a clean PC.

The installation changes were tested in a disposable Windows Sandbox with networking disabled. No personal host folders were shared into that test. The no-runtime preview test covers PDF, DOCX, XLSX, PNG, and text.

## Updates From Earlier Versions

The compatibility `search-in-update.json` and `update.json` endpoints now announce this release, including its exact installer SHA-256. Existing public builds with online update checks enabled can detect, download, and verify the update through their existing update UI. The new workspace continues using promptedteam/searchin GitHub Releases for its own update checks.

Some early local-only builds had online updates compiled out. They need one manual installation; a server feed cannot enable code that was disabled in those binaries.

Existing 3.x settings and indexes are retained. Older 1.x/2.x data is preserved in its original location, but is not automatically imported into the new workspace. Back up settings and indexes before changing major versions. This release does not uninstall the old app or remove its data silently.

## Downloads

- **SEARCH-IN-3.1.11-Setup.exe**: normal installation and updates, with the app and shortcuts named SEARCH-IN.
- **SEARCH-IN-3.1.11-Portable.exe**: extracts the complete app into a folder you choose. Keep SEARCH-IN.exe and the backend folder together. Extraction creates no uninstall entry, shortcuts, service, or default-app registration.

Windows 10/11 x64, Windows build 17763 or later. Full previews use Microsoft Edge WebView2. AI meaning search needs a supported local model and a prepared index. Cloud AI OCR remains optional and requires confirmation; provider charges may apply.

Both packages include application and third-party notices, without personal documents, databases, credentials, downloaded AI models, or application source uploads. Packages are not code-signed; verify the promptedteam release URL and SHA256SUMS.txt before running them.

The All Files same-account/elevation connection fix from 3.1.10 is retained. The new website and four captioned walkthroughs are at https://searchin.pages.dev/.
