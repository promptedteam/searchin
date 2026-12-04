# SEARCH-IN 3.1.10

A new explorer-style workspace with tabs, filename and In-File search, matching excerpts, a reusable Search Index window, local meaning search, and document previews beside results.

## Downloads

- **SEARCH-IN-3.1.10-Setup.exe:** recommended for normal installation. The app and shortcuts are named SEARCH-IN. Existing registered 3.x settings and indexes are retained.
- **SEARCH-IN-3.1.10-Portable.exe:** extracts the complete portable app into a folder you choose. It does not create an uninstall entry, shortcuts, a Windows service, or default-file-manager registration. Run SEARCH-IN.exe inside the extracted folder and keep its backend files together.

## Included Fix

Fixes All Files reporting “Access to the path is denied” when the filename helper and desktop app run at different elevation levels for the same Windows account. The helper remains restricted to that account and Local System, with network logons denied. Document permissions are not changed.

The old failure was reproduced, the corrected packaged helper passed, and both packages were checked by extraction and payload hashes. No personal documents, databases, indexes, API credentials, or downloaded models are bundled.

## Requirements And Notes

Windows 10/11 x64. The backend includes its .NET runtime. Full document previews use Microsoft Edge WebView2; Setup offers the Microsoft runtime bootstrapper when needed. That runtime download requires internet. The portable package includes the bootstrapper under backend/Prerequisites for separate, explicit installation.

Smart Search requires a supported local model and prepared text. Scans need text extraction or OCR first. Cloud AI OCR remains optional, requires confirmation, and is subject to provider limits and charges.

Packages are not code-signed. Windows may show a SmartScreen or publisher warning; check the promptedteam release URL and SHA256SUMS.txt before running them.

Back up settings and indexes before a major-version change. The older 2.x application data is not automatically migrated. The legacy 1.x/2.x update feeds remain unchanged to avoid silently migrating older installations; install this major version manually. Earlier releases remain available.

Application and third-party notices remain supplied inside both packages. No application source code is included in this release's uploaded assets.

The redesigned website and four new one-minute walkthroughs are available at https://searchin.pages.dev/guides/. Recordings show the actual 3.1.9 interface, which is unchanged by the 3.1.10 connection fix, using fictional everyday documents with English captions.
