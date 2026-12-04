# SEARCH-IN 3.1.12

## Improvements

- Improved upgrade handling for existing SEARCH-IN installations.
- Consolidated the application entry and shortcuts during upgrades.
- Preserved local settings and encrypted credentials, with verified index backups.
- Added previously indexed documents to the current workspace without replacing its existing records.
- Included Word-to-PDF conversion for selected DOC / DOCX files, without external script setup. Microsoft Word is required.
- Retained faster offline installation and optional full-preview support.

## Downloads

- **Setup**: recommended for installation and updates. Administrator approval may be required to replace a system-wide installation.
- **Portable**: extracts an independent app folder. Keep SEARCH-IN.exe and backend together; portable extraction does not upgrade an installed copy.

Windows 10/11 x64, build 17763 or later. Full document previews use Microsoft Edge WebView2. Smart Search requires a supported local model and prepared index. Cloud OCR remains optional and requires confirmation.

Back up important settings before upgrading. Existing workspace records take precedence when combining indexes; previous settings and index snapshots are retained under backend\Data\UpgradeBackup. Packages are not code-signed. Verify the download source and SHA256SUMS.txt before running them.

[Website](https://searchin.pages.dev/) | [Tutorials](https://searchin.pages.dev/guides/) | [All releases](https://github.com/promptedteam/searchin/releases)
