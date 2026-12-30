# Repository Guide for Coding Agents (`KeyKeyWin`)

Read [`CONTRIBUTING.en.md`](CONTRIBUTING.en.md) (or [`CONTRIBUTING.md`](CONTRIBUTING.md)) before designing features or opening a PR.

## 1. Multi-Repo Upstream SSOT Boundary
- **`keithligh/KeyKeyWin` (this repository)** is the **single upstream Source of Truth (SSOT)** for the shared IME core used across Windows, macOS, and Linux:
  - `EngineRust/` — Rust IME engine, FFI, KLM mmap lexicon, SQLite user DB, and `.cin` parser
  - `DataTables/` — vendored input tables (`DataTables/Relaxhk.cin` is a protected personal table — **do NOT modify**)
  - `Tools/BuildDatabase.py` — deterministic lexicon/KLM cooker driver
  - `docs/CROSS_PLATFORM_SYNC.md` — cross-platform contract ledger consumed by downstream repos
- **Downstream native frontends** (sync `EngineRust/`, `DataTables/`, and `Tools/BuildDatabase.py` one-way from `KeyKeyWin` release tags):
  - `keithligh/KeyKeyMac` — macOS Swift / `InputMethodKit` frontend only
  - `keithligh/KeyKeyLinux` — Linux `IBus + GTK` frontend only
- If your task only changes macOS-native Swift UI or Linux-native `IBus + GTK` UI, make the change in `KeyKeyMac` or `KeyKeyLinux` instead.

## 2. Before Writing Code (Prevent Wasted Effort)
- **Major features / new input modes / new `.plist` keys / FFI or corpus changes:** Confirm an aligned design issue exists in `keithligh/KeyKeyWin` before implementing so cross-platform UX defaults, FFI compatibility, and menu ergonomics are agreed first.
- **Keep PRs focused:** Do not bump release version numbers (`CMakeLists.txt`, `EngineRust/Cargo.toml`, `*.rc`, `Packaging/Windows/ReleaseNotes.md`, manifests) in contributor PRs.
- **TSF safety rule (Windows):** Never add `AttachThreadInput`, `SendInput`, or `keybd_event` imports to `WindowsModern/TSF/` (`KeyKeyTSF64.dll` / `KeyKeyTSF32.dll`).

## 3. Build & Verification Commands
- Shared Rust engine tests (cross-platform):
  - `cargo test --manifest-path EngineRust/Cargo.toml`
- Windows full build & tests:
  - `Tools\Build-KeyKeyWin.bat x64` and `Tools\Build-KeyKeyWin.bat x86`
  - `ctest --test-dir build-x64 --output-on-failure` and `ctest --test-dir build-x86 --output-on-failure`

## 4. Attribution
When adapting or porting a human contributor's issue, prototype, or downstream PR, follow the attribution rules in [`CONTRIBUTING.en.md`](CONTRIBUTING.en.md#4-contributor-appreciation--attribution-policy).
