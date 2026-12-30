# Contributing to KeyKeyWin

> **[繁體中文版 → `CONTRIBUTING.md`](CONTRIBUTING.md)**

Thank you for your interest in the **KeyKey** open-source IME family! To keep all three platforms in sync, help every contribution land smoothly, and ensure every contributor receives clear recognition, please take two minutes to read this guide before opening an Issue or Pull Request.

---

## 1. 3-OS Repository Topology (Upstream SSOT)

KeyKey spans three repositories, with **`keithligh/KeyKeyWin`** serving as the **single upstream Source of Truth (SSOT)** for the shared IME engine and lexicon pipeline:

| Repository | Role | Owned Paths | Submit Issues / PRs Here For |
| :--- | :--- | :--- | :--- |
| **[`keithligh/KeyKeyWin`](https://github.com/keithligh/KeyKeyWin)** *(Upstream SSOT)* | Shared Core + Windows 11 | `EngineRust/`, `DataTables/`, `Tools/BuildDatabase.py`, `docs/CROSS_PLATFORM_SYNC.md`, `WindowsModern/`, `Packaging/Windows/` | All shared IME engine logic (Smart Cantonese, BlendedMixed, Cangjie, Quick, Stroke 5, Bopomofo, Hanyu Pinyin, Associated Phrases, English Translation, SQLite user DB, KLM lexicon), table changes, cross-platform feature proposals, and Windows 11 TSF/UI/installer |
| **[`keithligh/KeyKeyMac`](https://github.com/keithligh/KeyKeyMac)** *(Downstream macOS)* | macOS Native Frontend | `MacOS/` (Swift `InputMethodKit`, macOS Preferences, `.pkg` / `.dmg`) | macOS-native UI, `InputMethodKit` integration, macOS shortcuts, and macOS installer only *(shared core synced one-way from `KeyKeyWin` tags via `Tools/sync-from-keykeywin.sh`)* |
| **[`keithligh/KeyKeyLinux`](https://github.com/keithligh/KeyKeyLinux)** *(Downstream Linux)* | Linux Native Frontend | `Linux/` (`IBus + GTK`, Linux UI & `.deb` packaging) | Linux-native UI, `IBus + GTK`, Wayland / X11, and `.deb` packaging only *(shared core synced one-way from `KeyKeyWin` tags)* |

> **Why must shared-core changes land in `KeyKeyWin` first?**
> `KeyKeyMac` and `KeyKeyLinux` overwrite `EngineRust/`, `DataTables/`, and `Tools/BuildDatabase.py` one-way from `KeyKeyWin` release tags (see [`docs/CROSS_PLATFORM_SYNC.md`](docs/CROSS_PLATFORM_SYNC.md)). Direct edits to `EngineRust/` in downstream repos cannot be safely merged because the next sync would overwrite them or cause cross-platform divergence.

---

## 2. Discuss First for Major Features

- **Small bug fixes, tests, and docs:** Direct Pull Requests are welcome.
- **Major features:** For new input modes, new `.plist` or FFI keys, ranking or default-key changes, or lexicon structure changes, please open a short design issue in [`keithligh/KeyKeyWin/issues`](https://github.com/keithligh/KeyKeyWin/issues/new/choose) first so we can align cross-platform UX and architecture before writing code.
- **Protected file:** `DataTables/Relaxhk.cin` is the author's personal table; please do not modify it in PRs.
- **Release versions:** Contributor PRs do not need to bump version numbers (`CMakeLists.txt`, `EngineRust/Cargo.toml`, `*.rc`, `Packaging/Windows/ReleaseNotes.md`, etc.); versions are updated by the maintainer at release time.

---

## 3. Note for AI Coding Agents

AI-assisted contributions (Claude Code, Codex, Cursor, Copilot, Windsurf, Antigravity, etc.) are welcome, provided:

1. Your agent reads root [`AGENTS.md`](AGENTS.md) and this guide before editing code.
2. You personally understand and test all submitted code and tests.
3. If a task in `KeyKeyMac` or `KeyKeyLinux` touches `EngineRust/`, `DataTables/`, or `Tools/BuildDatabase.py`, stop and open the design issue or PR in `keithligh/KeyKeyWin` instead.

---

## 4. Contributor Appreciation & Attribution Policy

Every community report, idea, prototype, and Pull Request is a valued contribution. We never take someone else's ideas without credit, and we never let a contributor's effort go to waste. While KeyKey is still solo-maintained for now (without `Co-authored-by:` trailers), we warmly recognize everyone's help as valued **Contributors**:

1. **Merged Pull Requests:** PRs that fit the cross-platform architecture and pass tests are merged directly, preserving full GitHub PR and Contributor history.
2. **Credits in Commits & Release Notes:** Changes inspired by community reports, suggestions, or prototypes explicitly credit `@handle` and link the originating cross-repo issue or PR in commits (`Reported-by:`, `Suggested-by:`, `Ref:`), and thank contributors under **`特別鳴謝 / Community Credits`** in `Packaging/Windows/ReleaseNotes.md`.
3. **Respect for Unmerged Prototypes:** If a downstream or out-of-scope PR cannot be merged as-is due to cross-platform architecture or default UX fit, we explain why thoughtfully, and we always ask the original author before building on their idea upstream — with full public credit in commits and release notes.

---

## 5. Local Build & Test Quickstart

- **Shared Rust engine tests (runs on Windows, macOS, and Linux):**
  ```bash
  cargo test --manifest-path EngineRust/Cargo.toml
  ```
- **Full Windows 11 build & tests** (requires VS Build Tools, Rust `x86_64` / `i686` MSVC, and Python 3):
  - `Tools\Build-KeyKeyWin.bat x64` and `Tools\Build-KeyKeyWin.bat x86`
  - `ctest --test-dir build-x64 --output-on-failure` and `ctest --test-dir build-x86 --output-on-failure`
  - Never add `AttachThreadInput`, `SendInput`, or `keybd_event` imports to `WindowsModern/TSF/` (`KeyKeyTSF64.dll` / `KeyKeyTSF32.dll`).

For security reports see [`SECURITY.md`](SECURITY.md); for community guidelines see [`CODE_OF_CONDUCT.md`](CODE_OF_CONDUCT.md).
