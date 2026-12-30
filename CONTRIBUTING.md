# 貢獻指南（KeyKeyWin）

> **[English version → `CONTRIBUTING.en.md`](CONTRIBUTING.en.md)**

感謝你有興趣參與 **KeyKey** 開源輸入法家族！為了避免三個平台出現分叉、讓每一份投入都能順利落地，並確保每一份心血都獲得應有的尊重與致謝，請在提交 Issue 或 Pull Request 前先花兩分鐘閱讀本指南。

---

## 1. 三平台架構與唯一上游真相來源（SSOT）

KeyKey 橫跨三個倉庫，共用引擎、詞庫與字碼表的唯一上游真相來源是 **`keithligh/KeyKeyWin`**：

| 倉庫 | 角色 | 負責範圍 | 適合提交的 Issue／PR |
| :--- | :--- | :--- | :--- |
| **[`keithligh/KeyKeyWin`](https://github.com/keithligh/KeyKeyWin)**（上游主倉庫） | 共用核心＋Windows 11 | `EngineRust/`、`DataTables/`、`Tools/BuildDatabase.py`、`docs/CROSS_PLATFORM_SYNC.md`、`WindowsModern/`、`Packaging/Windows/` | 所有共用輸入法引擎邏輯（智慧粵語、混合輸入、倉頡、速成、五筆畫、注音、漢語拼音、聯想詞、英譯、SQLite 個人詞庫、KLM 詞庫）、字碼表變更、跨平台功能建議，以及 Windows 11 原生介面與安裝程式 |
| **[`keithligh/KeyKeyMac`](https://github.com/keithligh/KeyKeyMac)**（macOS 下游） | macOS 原生前端 | `MacOS/`（Swift `InputMethodKit`、macOS 偏好設定、`.pkg`／`.dmg`） | 僅限 macOS 原生介面、`InputMethodKit` 整合、macOS 快捷鍵與安裝程式（共用核心由 `KeyKeyWin` 標籤經 `Tools/sync-from-keykeywin.sh` 單向同步） |
| **[`keithligh/KeyKeyLinux`](https://github.com/keithligh/KeyKeyLinux)**（Linux 下游） | Linux 原生前端 | `Linux/`（`IBus + GTK`、Linux 介面與 `.deb` 套件） | 僅限 Linux 原生介面、`IBus + GTK`、Wayland／X11 與 `.deb` 打包（共用核心由 `KeyKeyWin` 標籤單向同步） |

> **為什麼共用引擎改動必須先提交到 `KeyKeyWin`？**
> `KeyKeyMac` 與 `KeyKeyLinux` 每次同步都會由 `KeyKeyWin` 的發佈標籤（Git tag）單向覆寫 `EngineRust/`、`DataTables/` 與 `Tools/BuildDatabase.py`（詳見 [`docs/CROSS_PLATFORM_SYNC.md`](docs/CROSS_PLATFORM_SYNC.md)）。直接修改下游倉庫的 `EngineRust/` 無法安全合入，否則下次同步時會被覆蓋或導致三個平台行為分叉。

---

## 2. 重大功能先討論設計

- **小型錯誤修正、測試補充、文件改善：** 歡迎直接提交 Pull Request。
- **重大功能請先開 Issue 討論：** 若涉及新輸入法模式、新 `.plist` 或 FFI 介面、候選字排序或預設按鍵改動、詞庫結構變更，請先到 [`keithligh/KeyKeyWin/issues`](https://github.com/keithligh/KeyKeyWin/issues/new/choose) 開一個簡短的設計討論 Issue，先對齊三平台產品定位與預設體驗再動工，避免方向落差而需要大幅重寫。
- **受保護檔案：** `DataTables/Relaxhk.cin` 為作者個人長期維護字表，請勿在 PR 中修改。
- **版本號與發佈筆記：** 貢獻者 PR 不需要修改版本號（`CMakeLists.txt`、`EngineRust/Cargo.toml`、`*.rc`、`Packaging/Windows/ReleaseNotes.md` 等），發佈時由維護者統一更新。

---

## 3. 使用 AI Coding Agent 的開發者

歡迎使用 AI 輔助開發（Claude Code、Codex、Cursor、Copilot、Windsurf、Antigravity 等），動工前請留意：

1. 請讓你的 Agent 先閱讀根目錄的 [`AGENTS.md`](AGENTS.md) 與本文件。
2. 所有提交的程式碼與測試都應經由你本人理解並實測通過。
3. 若任務在 `KeyKeyMac` 或 `KeyKeyLinux` 中涉及 `EngineRust/`、`DataTables/` 或 `Tools/BuildDatabase.py`，請先切回 `keithligh/KeyKeyWin` 開設設計 Issue 或 PR。

---

## 4. 貢獻者致謝與署名承諾

每一份社群回報、構想、原型與 PR 都是珍貴的貢獻。我們絕不私吞他人的構想，亦絕不讓貢獻者努力白費。現階段 KeyKey 仍為單人維護專案（暫未採用 `Co-authored-by` 機制），我們會以 **Contributor（貢獻者）** 的方式真誠記錄並感謝大家的每一份協助：

1. **Pull Request 合入紀錄：** 符合跨平台架構與測試標準的 PR 會直接合入，完整保留貢獻者在 GitHub 上的 PR 與 Contributor 紀錄。
2. **Commit 與發佈筆記公開致謝：** 凡來自社群的錯誤回報、構想建議或原型啟發，皆會在 commit 訊息清楚註明來源連結（例如 `Reported-by: @handle`、`Suggested-by: @handle`、`Ref: keithligh/KeyKeyMac#10`），並在雙語發佈筆記（`Packaging/Windows/ReleaseNotes.md`）的 **`特別鳴謝 / Community Credits`** 段落向相關貢獻者致謝。
3. **尊重每一份心血與構想：** 若某個 PR 因跨平台架構或預設體驗考量暫時未能原樣合入，我們會細心說明原因；若日後希望借鑑其中的構想於上游重新實作，一定先徵詢原作者意願，並在 Commit 與發佈筆記中公開致謝。

---

## 5. 本地建置與測試

- **Rust 共用引擎單元測試（跨平台皆可先跑）：**
  ```bash
  cargo test --manifest-path EngineRust/Cargo.toml
  ```
- **Windows 11 完整建置與測試**（需 VS Build Tools、Rust `x86_64`／`i686` MSVC 與 Python 3）：
  - `Tools\Build-KeyKeyWin.bat x64` 與 `Tools\Build-KeyKeyWin.bat x86`
  - `ctest --test-dir build-x64 --output-on-failure` 與 `ctest --test-dir build-x86 --output-on-failure`
  - 請勿在 TSF DLL（`KeyKeyTSF64.dll`／`KeyKeyTSF32.dll`）中引入 `AttachThreadInput`、`SendInput` 或 `keybd_event`。

安全回報請參閱 [`SECURITY.md`](SECURITY.md)；社群互動準則請參閱 [`CODE_OF_CONDUCT.md`](CODE_OF_CONDUCT.md)。
