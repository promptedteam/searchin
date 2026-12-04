# SEARCH-IN Privacy

SEARCH-IN is a local-first Windows search application, formerly LOCALOCR.

## Local Data

Filename catalogs, extracted document text, content-index databases, indexing progress, bookmarks, directory scopes, and previews remain on the computer. The application has no telemetry, analytics, or advertising client.

The 3.x workspace keeps its local UI data beside the application in `data`, and its backend configuration and indexes under `backend\Data`. Portable copies carry that local data with their folder. API credentials are protected for the Windows account. Do not upload your installed or populated portable folder as a release: it can contain private settings and indexes.

Older 1.x/2.x configuration, indexes and bookmarks retain their established locations, including `%LOCALAPPDATA%\SEARCH-IN\Config` and the existing state directory. The new workspace does not silently delete or automatically import that data.

## Update Requests

SEARCH-IN 2.1.0.103 and later check the public GitHub distribution channel over HTTPS. A release-hosted `search-in-update.json` is used first, with a default-branch fallback. Checks are quiet; an available update displays a download indicator rather than opening an automatic popup.

Only after the user opens the updater and chooses Download does SEARCH-IN retrieve Setup, show progress, verify SHA-256, and ask before launching it. Requests include standard connection information such as IP address and user agent. They do not include document contents, names, paths, search terms, or index data.

The `search-in-update.json` and legacy `update.json` compatibility channels announce the current SEARCH-IN installer, with its SHA-256, so update-enabled older public builds can discover the new workspace. They do not silently install it or import old data. Earlier local builds with online checks compiled out still need a one-time manual installation.

## Optional AI OCR

Local extraction runs first. Only eligible files still lacking usable text enter the AI Pending queue. AI work starts after a user-configured provider and explicit confirmation of a bounded run. The selected provider or CLI may receive file contents; its pricing, quotas, retention, and account terms apply.

- API key collections and imported Google credentials are encrypted for the current Windows account, not written in plaintext to `settings.json` or GitHub.
- Codex, Claude, and Gemini CLI integrations use their own installed authentication; SEARCH-IN does not read or display their login tokens.
- Imported `.costf` files are read locally. Protect the original file separately.
- Key rotation and cooldown waiting do not bypass provider quotas or terms.

The reserved server menu is not an active cloud-storage connection. Public tutorial media uses synthetic files, fictional paths, and an invalid demo key only.

## Removal

The uninstaller removes application binaries and its service, not your retained per-user configuration automatically. Close SEARCH-IN and its indexer before deliberately removing local configuration or index data. LOCALOCR 1.x data is not silently deleted or converted by the SEARCH-IN installer.
