<div align="center">

<img src="docs/assets/mark.svg" alt="SEARCH-IN" width="80">

# SEARCH-IN

### Your files. More ways to find them.

[![Latest release](https://img.shields.io/github/v/release/promptedteam/searchin?display_name=tag&style=flat-square&color=fb923c)](https://github.com/promptedteam/searchin/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/promptedteam/searchin/total?style=flat-square&color=fb923c)](https://github.com/promptedteam/searchin/releases)
![Windows](https://img.shields.io/badge/Windows-10%20%7C%2011-37383c?style=flat-square)

**[Download Setup](https://github.com/promptedteam/searchin/releases/download/3.1.11/SEARCH-IN-3.1.11-Setup.exe)** · **[Download Portable EXE](https://github.com/promptedteam/searchin/releases/download/3.1.11/SEARCH-IN-3.1.11-Portable.exe)**

[Website](https://searchin.pages.dev/) · [New walkthroughs](https://searchin.pages.dev/guides/) · [Release notes](https://github.com/promptedteam/searchin/releases/tag/3.1.11)

<a href="https://github.com/promptedteam/searchin/stargazers"><img alt="Star SEARCH-IN on GitHub" src="https://img.shields.io/github/stars/promptedteam/searchin?style=for-the-badge&logo=github&label=STAR%20SEARCH-IN&color=20a464&labelColor=1b2430&cacheSeconds=300"></a>

</div>

[![Real SEARCH-IN workspace with matching document text and a highlighted preview](docs/assets/screens/infile-1440.webp)](https://searchin.pages.dev/)

## Find More Than A Filename

Keep your folders and ongoing tasks in tabs. Search names, find words inside indexed documents, or use a supported local model to find prepared documents by meaning. Read matching excerpts and inspect the original document beside the results.

| Feature | What it does |
| --- | --- |
| **Files** | Find names and paths across connected internal and USB drives. Use type, size, and date filters. |
| **In-File** | Search extracted document text and OCR, with matching excerpts and supported preview highlights. |
| **Smart Search** | Search supported documents by meaning using a local model and prepared text. Select its locations independently. |
| **Search Index** | Manage local extraction, OCR, meaning search, locations, and activity in one reusable window. |
| **Previews** | Inspect supported PDF, Word, spreadsheet, image, text, and other formats without losing your place. |
| **Your workspace** | Tabs, favorites, multiple layouts, light/dark/system themes, and configurable actions. |
| **Optional AI OCR** | Review the provider and files before confirming an upload. Provider charges and limits may apply. |

Smart Search needs a supported model and an index. Scans need readable text or OCR first. Protected, offline, and unsupported files may be unavailable. Advanced document layouts and individual preview formats have limits.

## New In 3.1.11

Setup installs offline without downloading an AI model or waiting for Microsoft WebView2. Full-preview support is an optional background download, unchecked by default; basic previews remain available without it. Extraction uses a faster compression profile. Clean-Windows verification uses a disposable Sandbox with networking disabled.

The old app's compatibility feeds now announce the current release with the exact installer SHA-256, so update-enabled public 1.x/2.x builds can discover and download it through their existing updater. Early local-only builds with online checks compiled out still need one manual installation.

Fixes All Files reporting **“Access to the path is denied”** when the filename helper and desktop run at different elevation levels for the same Windows account. The helper remains limited to that account and Local System, with network logons denied. Document permissions are not changed and existing indexes are not reset.

Both packages were checked by extraction and payload checksums. The old connection failure was reproduced and the corrected packaged helper passed.

## Setup Or Portable

| Download | How to use it |
| --- | --- |
| [**Setup EXE**](https://github.com/promptedteam/searchin/releases/download/3.1.11/SEARCH-IN-3.1.11-Setup.exe) | Recommended for normal installation. The app and shortcuts are named SEARCH-IN. Registered 3.x settings and indexes are retained. |
| [**Portable EXE**](https://github.com/promptedteam/searchin/releases/download/3.1.11/SEARCH-IN-3.1.11-Portable.exe) | Extract into a folder you choose, then run SEARCH-IN.exe inside it. Keep the backend files together. No uninstall entry, shortcuts, service, or default-app registration is created by extraction. |

Windows 10/11 x64, build 17763 or later. The backend includes its .NET runtime. Full previews use Microsoft Edge WebView2; Setup offers an optional background download, off by default. You can choose Enable full preview in the app later. Portable includes the Microsoft bootstrapper under backend/Prerequisites for explicit installation. Only this optional runtime download requires internet; the app itself installs offline.

The packages are not code-signed. Windows may show a SmartScreen or publisher warning. Confirm this promptedteam release and compare [SHA256SUMS.txt](https://github.com/promptedteam/searchin/releases/download/3.1.11/SHA256SUMS.txt):

```powershell
Get-FileHash .\SEARCH-IN-3.1.11-Setup.exe -Algorithm SHA256
Get-FileHash .\SEARCH-IN-3.1.11-Portable.exe -Algorithm SHA256
```

Back up your settings and indexes before a major-version change. Older 1.x/2.x data is preserved in its original location but is not automatically imported into the new workspace. Existing registered 3.x settings and indexes are retained. Update-enabled older public builds can use Check for Updates; builds with checks compiled out need one manual installation. [Earlier releases](https://github.com/promptedteam/searchin/releases) remain available.

## Four New One-Minute Walkthroughs

**Play all four videos directly here on GitHub.** Use full screen for the clearest application text. The recordings are silent; English captions and transcripts are available on the [tutorial website](https://searchin.pages.dev/guides/).

These recordings use the real 3.1.9 interface, unchanged by later connection and installer fixes, and fictional everyday documents. They are paced demonstrations, not speed benchmarks. No cloud OCR request is made.

<table>
<tr>
<td width="50%" valign="top">

### One Workspace, Fewer App Switches

https://github.com/user-attachments/assets/5adfa2c2-2dad-40cc-a16c-5dcd15d8dc80

**1 minute.** Browse folders, keep tasks in tabs, and preview documents beside your files.

[Captions and transcript](https://searchin.pages.dev/guides/#01-installation-walkthrough)

</td>
<td width="50%" valign="top">

### Make Documents Searchable

https://github.com/user-attachments/assets/d139adc7-6c3e-4d29-9926-80e0cb89b7d8

**1 minute.** Choose locations, extract text locally, and review optional AI OCR before uploading.

[Captions and transcript](https://searchin.pages.dev/guides/#02-first-index-and-ai)

</td>
</tr>
<tr>
<td width="50%" valign="top">

### Find And Filter Without Losing Your Place

https://github.com/user-attachments/assets/3d78105c-980a-44f1-ada4-bfcde6357416

**1 minute.** Search names across your PC, narrow results with filters, and keep the preview alongside them.

[Captions and transcript](https://searchin.pages.dev/guides/#03-files-and-folders)

</td>
<td width="50%" valign="top">

### Find What Filenames Miss

https://github.com/user-attachments/assets/9099fad9-cd91-4f6c-830e-fa6d1c6ef23d

**1 minute.** Search indexed document text, read matching excerpts, and inspect highlighted previews.

[Captions and transcript](https://searchin.pages.dev/guides/#04-in-file-and-preview)

</td>
</tr>
</table>

## Privacy And Distribution

Local indexing, previews, and local meaning search operate on your PC. Cloud OCR sends files only after you confirm a run. No personal documents, databases, indexes, credentials, or downloaded models are bundled.

This repository contains public documentation, website assets, approved demonstration media, and release metadata. **No application source code is uploaded here.** Setup and Portable binaries are release assets, not files committed to the main branch. Application and third-party notices remain included; this distribution description does not replace their license terms.

[Privacy](https://searchin.pages.dev/privacy/) · [Security](SECURITY.md) · [Help and feedback](https://github.com/promptedteam/searchin/issues)

---

SEARCH-IN 3.1.11 · By promptedteam · Formerly LOCALOCR
