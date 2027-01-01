<div align="center">

<img src="docs/assets/mark.svg" alt="SEARCH-IN" width="80">

# SEARCH-IN

### Your files. More ways to find them.

[![Latest release](https://img.shields.io/github/v/release/promptedteam/searchin?display_name=tag&style=flat-square&color=fb923c)](https://github.com/promptedteam/searchin/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/promptedteam/searchin/total?style=flat-square&color=fb923c)](https://github.com/promptedteam/searchin/releases)
![Windows](https://img.shields.io/badge/Windows-10%20%7C%2011-37383c?style=flat-square)

**[Download Setup](https://github.com/promptedteam/searchin/releases/download/3.1.18/SEARCH-IN-3.1.18-Setup.exe)** · **[Download Portable EXE](https://github.com/promptedteam/searchin/releases/download/3.1.18/SEARCH-IN-3.1.18-Portable.exe)**

[Website](https://searchin.pages.dev/) · [New walkthroughs](https://searchin.pages.dev/guides/) · [Release notes](https://github.com/promptedteam/searchin/releases/tag/3.1.18)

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
| **Image conversion** | Batch-convert images offline to 19 output formats, including AVIF, JPEG XL, WebP and JPEG 2000. Choose quality and output folders while keeping originals unchanged. |
| **Word to PDF** | Convert selected DOC / DOCX files using the included converter. Microsoft Word is required; no external script setup is needed. |
| **Optional AI OCR** | Review the provider and files before confirming an upload. Provider charges and limits may apply. |

Smart Search needs a supported model and an index. Scans need readable text or OCR first. Protected, offline, and unsupported files may be unavailable. Advanced document layouts and individual preview formats have limits.

## Version 3.1.18: Search Performance and Reliability

- Reduced memory use when searching large file collections.
- Improved background indexing for files created, renamed or moved across connected drives.
- Setup now waits for the previous SEARCH-IN workers to exit before replacing files.

The first launch after updating may refresh the filename catalog in the background. Existing settings and document indexes are retained.

**Upgrade note:** Use **Check for Updates** or run Setup. If you are on 3.1.16.1, run Setup manually once to restore subsequent update checks.

## Offline Image Conversion

Convert images directly from your file workspace. Select one or more images, then choose **Convert images** from the context menu or press **Ctrl+Alt+Shift+I**.

- Export to PNG, JPEG, AVIF, WebP, JXL, TIFF, BMP, GIF, ICO, ICNS, J2K, JP2, JPF, PCD, PCX, PPM, PSD, PSB and TGA.
- Import supported HEIC, HEIF and XCF images. These formats are input-only.
- Choose an output folder and quality preset. Originals and existing output files are never overwritten.
- Reveal the converted image inside SEARCH-IN, with the result selected and your search workspace preserved.
- Improved temporary-workspace cleanup and a smaller installer using the shared Microsoft .NET runtime.

Conversion runs locally and offline, without uploading images or downloading an AI model. Layered images are flattened; animated and multi-page inputs use their first stored frame or page. Limits: 256 files per batch, 256 MiB per input, 96 megapixels and 16,384 pixels per side. Some advanced encoders take longer. XCF masks and effects, legacy ICNS encodings and other format-specific features have limitations; PCD output is limited to 768 x 512 pixels.

The multi-monitor Search Index, update-check, preview, local-data preservation and built-in Word-to-PDF improvements from previous releases are retained. File-access reliability improvements for All Files remain included; document permissions are unchanged.

## Setup Or Portable

| Download | How to use it |
| --- | --- |
| [**Setup EXE**](https://github.com/promptedteam/searchin/releases/download/3.1.18/SEARCH-IN-3.1.18-Setup.exe) | Recommended for installation and updates. Existing settings and indexes are retained. The app and shortcuts are named SEARCH-IN. Administrator approval may be required to replace a system-wide installation or install a missing Microsoft runtime. |
| [**Portable EXE**](https://github.com/promptedteam/searchin/releases/download/3.1.18/SEARCH-IN-3.1.18-Portable.exe) | Extract into a folder you choose, then run SEARCH-IN.exe inside it. Keep the backend files together. Portable extraction does not upgrade an installed copy, create shortcuts or change default apps. |

Windows 10/11 x64. A compatible **Microsoft .NET 10 Desktop Runtime x64** is required and is no longer bundled. Setup reuses an installed runtime, or offers to download and install it with your confirmation if missing. Full document previews use Microsoft Edge WebView2. Missing prerequisites are selected by default and can be deselected; downloading them requires internet access. No AI model is downloaded during setup. For offline setup, install the Microsoft prerequisites first.

For Portable, install the [.NET 10 Desktop Runtime x64](https://dotnet.microsoft.com/en-us/download/dotnet/10.0) separately if needed. A Microsoft-signed WebView2 bootstrapper is included under `backend/Prerequisites`; run it explicitly if full previews need that component. Conversion itself runs offline after the required runtime is installed.

The packages are not code-signed. Windows may show a SmartScreen or publisher warning. Confirm this promptedteam release and compare [SHA256SUMS.txt](https://github.com/promptedteam/searchin/releases/download/3.1.18/SHA256SUMS.txt):

```powershell
Get-FileHash .\SEARCH-IN-3.1.18-Setup.exe -Algorithm SHA256
Get-FileHash .\SEARCH-IN-3.1.18-Portable.exe -Algorithm SHA256
```

Back up important settings before upgrading. Existing workspace records take precedence when combining indexes; previous settings and index snapshots are retained under `backend\Data\UpgradeBackup`. Use **Check for Updates** for supported installed versions, or download Setup manually. [Earlier releases](https://github.com/promptedteam/searchin/releases) remain available.

If an earlier installation cannot check for updates, run the current Setup once to receive the repaired updater. Subsequent checks report their result directly in the app. Downloads and installation require your confirmation.

## Four New One-Minute Walkthroughs

**Play all four videos directly here on GitHub.** Use full screen for the clearest application text. The recordings are silent; English captions and transcripts are available on the [tutorial website](https://searchin.pages.dev/guides/).

These recordings demonstrate the earlier 3.1.9 interface using fictional everyday documents. Current appearance and features may differ; image conversion is new in 3.1.16.1 and is not shown in these recordings. They are paced demonstrations, not speed benchmarks. No cloud OCR request is made.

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

Local indexing, previews, image conversion and local meaning search operate on your PC. Cloud OCR sends files only after you confirm a run. No personal documents, databases, indexes, credentials or downloaded models are bundled.

This repository contains public documentation, website assets, approved demonstration media and release metadata. **No application source code is uploaded here.** Setup and Portable binaries are release assets, not files committed to the main branch. Application and third-party notices remain included; this distribution description does not replace their license terms.

[Privacy](https://searchin.pages.dev/privacy/) · [Security](SECURITY.md) · [Help and feedback](https://github.com/promptedteam/searchin/issues)

---

SEARCH-IN 3.1.18 · By promptedteam · Formerly LOCALOCR
