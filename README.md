# My Notebook — Offline Edition

A private, browser-based notebook that opens as a book. It stores notes only in your browser's local storage, runs entirely on your device, and makes no network requests.

**Main file:** `My-Notebook-Offline.html`
**Status:** Phase 1 — private notebook only. There is no AI, Noteagent tab, DrouT connection, or external sync.

---

## ⚠️ READ THESE WARNINGS FIRST ⚠️

> [!CAUTION]
> **Do not store high-value passwords, recovery codes, private keys, or real API keys in this notebook yet.**
> This is a testing build, not a hardened password manager. It has not been security-audited. Use fictional data while you test it. Keep real credentials in a dedicated password manager.

> [!WARNING]
> **Browser storage can be erased.**
> All notebook data lives in the local storage of the specific browser and profile you open it with. Clearing browser site data, using private/incognito mode, resetting the browser, or moving to another browser, profile, or device will lose or hide your notebook. There is no cloud sync and no server copy. **Export a JSON backup regularly.**

> [!WARNING]
> **A forgotten passphrase cannot be recovered.**
> If you enable encryption and forget the passphrase, the encrypted notebook cannot be opened or reset by this app. Write the passphrase down somewhere safe before using encryption.

> [!WARNING]
> **Exports are plain text, even when encryption is on.**
> JSON, CSV, Markdown, plain-text, and metadata exports are not encrypted. Full JSON backups contain complete note content, including credentials entries. Treat every exported file as private and store it securely.

> [!WARNING]
> **Sensitive-word detection is heuristic, not a guarantee.**
> The scan looks for common terms and patterns such as password, passphrase, secret, token, API key, private key, recovery code, bearer tokens, and some common key formats. It can **miss** disguised or unusual secrets and can **flag harmless text** — for example, an ordinary note mentioning "API". A clean scan is not proof that a note is safe. Manual review remains necessary.

> [!IMPORTANT]
> **Encryption is required to save sensitive entries.**
> By default, entries in the `credentials` folder — and entries flagged by the local safety scan — cannot be saved unless passphrase encryption is enabled. Enable it in **Settings**, then save again. Flagged drafts are held in **Action needed** rather than deleted.

> [!IMPORTANT]
> **This is not the desktop app yet.**
> This version does not create the `~/digital_notebook/` folder or separate JSON files per entry. Everything is kept inside the browser. It is a single-file HTML app for testing the workflow before building the full local application.

> [!NOTE]
> **No AI in this phase.**
> There is no local model, no cloud AI, no background agent, and no DrouT connection. Search, category suggestions, duplicate checks, and action extraction all run on your device. AI features are planned for a later phase after you approve this build.

> [!NOTE]
> **Unlocked notebook content is visible on screen.**
> Storage encryption protects the saved data in browser storage while locked. It does not protect notes currently open on your screen. Lock the notebook when stepping away, and keep your device screen protected.

---

## Getting started

1. Download `My-Notebook-Offline.html`.
2. Double-click it to open it in Chrome, Edge, or Firefox.
3. Click **New note** and write a test entry.
4. Pick tags, choose **Auto-detect** or a folder, then save.
5. Open **Settings** and review options before entering anything sensitive.

> [!TIP]
> Keep the notebook file in a permanent folder. If you open a different copy of the HTML file from another location, it may not see the notebook data saved by the first copy.

---

## What's included

| Area | What it does |
|---|---|
| **Notebook view** | Book-style layout with a contents page on the left and the selected entry on the right. |
| **Notes and tags** | Create, edit, delete, and tag entries; add custom tags. |
| **Folders** | `ideas`, `references`, `credentials`, `misc`, plus auto-detection by keywords. |
| **Search and filters** | Full-text search across titles, content, excerpts, tags, and folders; filter by folder, tag, and created date. |
| **Duplicate check** | SHA-256 hash of the normalized title plus the first 200 characters of content. Duplicates are skipped with a warning. |
| **Related ideas** | In the `ideas` folder, shows other idea entries sharing two or more tags. |
| **Action needed** | Suspicious or uncertain drafts are held for manual review with a red badge. Review actions: mark as not sensitive, keep protected, or edit. |
| **Credential masking** | Credential entries are hidden until you choose **Reveal locally**. Titles, excerpts, and tags are hidden in listings while masked. |
| **Encryption** | Optional passphrase encryption of the saved notebook using PBKDF2 + AES-GCM through the browser's Web Crypto API. Lock and unlock support. |
| **Action extraction** | Lines starting with `TODO:`, `FIXME:`, `NEXT:`, `DECISION:`, or `AGREED:` appear in **Open actions** with checkboxes. |
| **Entry history** | Earlier versions are kept per entry, with a basic compare view and restore. |
| **Credential age warning** | Shows a reminder when credential entries are older than the configured number of days. |
| **Export and backup** | Full JSON backup, metadata-only JSON index, CSV, Markdown index, and plain-text bundle. Import JSON backups; duplicate IDs are skipped. |
| **Health check** | Settings shows entry counts, review queue size, open actions, and basic structural checks. |

---

## How the privacy flow works in this build

```text
New or edited entry
        │
        ▼
Local scan for sensitive terms and patterns
        │
        ├── No match ──► saved in chosen/auto-detected folder
        │
        └── Match ─────► if encryption is off: save is blocked
                         if encryption is on: held in Action needed
                                              and excluded from ordinary browsing
```

- Flagged entries are never silently deleted.
- While an entry sits in **Action needed**, its title, excerpt, and content are hidden from the queue and ordinary listings.
- **Not sensitive** resolves a false positive and returns the entry to its intended folder.
- **Keep protected** moves it to `credentials`, where it stays masked unless revealed.

> [!WARNING]
> **Pausing or locking is a convenience, not a security boundary.**
> The main protection is that this build has no agent that can read your files at all. When AI is added later, the real boundary must be explicit selection, minimization, and approval before anything leaves the notebook.

---

## Browser and storage notes

- Tested structurally for modern Chrome, Edge, and Firefox. Requires the Web Crypto API for encryption.
- Encryption uses the passphrase to derive a key stored only in memory during the session. The passphrase itself is not saved.
- Data is saved to `localStorage` under a notebook key (or an encrypted vault key when encryption is on).
- There is no account, no telemetry, and no external request.

> [!CAUTION]
> **Browser extensions or another person using your unlocked device can still see your notebook.**
> Local-only does not mean invulnerable. Use a trusted browser profile, lock your screen, and keep backups in a safe place.

---

## Backups and moving between devices

1. Open **Export & backup**.
2. Export **Full JSON backup**.
3. Store the file somewhere private. It is plain text.
4. On another device or browser, open the notebook and use **Import backup**.
5. Review **Action needed** after importing; entries with sensitive matches are held there.

> [!IMPORTANT]
> **Encryption settings do not travel with a JSON backup.**
> A restored notebook has no passphrase encryption until you enable it again in Settings. The imported data is written to the new browser's local storage according to the current encryption setting.

---

## Known limits

- **Single-browser storage only** — no sync, no multi-device sharing, no folder files.
- **No undo after deletion** — deletion removes the entry unless you have an export or an earlier backup.
- **Plain-text exports** — users are responsible for protecting downloaded files.
- **Heuristic scans** — false positives and false negatives are both possible.
- **Browser-dependent storage limits** — very large notebooks may hit local storage quotas.
- **Not yet a desktop/CLI app** — the planned folder structure, per-entry JSON files, and DrouT integration belong to the next phase.

---

## Next phase (not included here)

Planned only after you test this version and approve it:

- Proper local folder storage (`~/digital_notebook/`).
- Per-entry JSON files and `metadata.json` index.
- Deletion recovery and stronger version history.
- A chat interface for **Noteagent** with local-first search.
- A privacy broker and approval flow for selected notes.
- Optional DrouT routing for external AI, with explicit per-request confirmation.

> [!IMPORTANT]
> **Nothing in this file connects to DrouT or any AI service.**
> Do not assume AI behavior exists until the next build is delivered and reviewed.

---

## Quick testing checklist

- [ ] Create notes in each folder and verify auto-detection.
- [ ] Add custom tags and filter by tag.
- [ ] Search by title, content, and tag; combine with folder and date filters.
- [ ] Try saving the same note twice to confirm the duplicate warning.
- [ ] Create two idea entries with at least two shared tags and check related ideas.
- [ ] Enable encryption, then save a credential entry and confirm masking.
- [ ] Add a test note containing "password" and confirm it goes to Action needed.
- [ ] Resolve one item as **Not sensitive** and one as **Keep protected**.
- [ ] Use `TODO: test follow-up` and check Open actions.
- [ ] Export each format, then import a JSON backup into a clean browser profile.
- [ ] Lock and unlock the notebook, and confirm a wrong passphrase is rejected.
