## KeyKey for Windows 11 v1.1.1

本版本以繁體中文與英文雙語發佈版本說明。
KeyKey for Windows 11 publishes bilingual Traditional Chinese and English release notes.

### 繁體中文

- **徹底修正中文候選視窗偶發消失與輸入法狀態鎖死問題：**
  - **即時組字表格前綴補全與無效鍵防護（鬆馳耶魯 `RelaxHK`、新耶魯 `NewYale` 及啟用即時組字之 `.cin` 表格）：** 輸入多字母粵語讀音的中間前綴空缺（例如 `che` -> `cheu` -> `cheun` -> `cheung`「長」、`je` -> `jeu` -> `jeun` -> `jeung`「章」）時即時顯示最短匹配候選，不再中途閃失；誤按無對應字根的字母（例如 `RelaxHK` 中空閒誤按 `i`/`q`/`r`/`v`/`z`，或於候選窗開啟時誤按無效延伸鍵如 `ngo` + `q`）將即時響鈴拒收並保留原候選窗，杜絕靜默吞字達 20 鍵的死鎖現象。
  - **Windows 11 TSF 與跨程序視窗穩定性強化：**
    - 於單一 TSF Context 瀏覽器分頁（Chromium／Electron）中，無論選取範圍是否變動皆以零鎖定 `OnEndEdit` 即時刷新 `InputScope`，徹底消除由密碼欄切回空白一般文字欄時的殘留鎖死，並於唯讀回呼偵測密碼欄時非同步清除預編輯字元。
    - 當宿主暫時拒絕同步編輯鎖（`TF_S_ASYNC`）時立即於 UI 執行緒顯示並更新候選視窗，同時於使用者按 `Esc`／`Backspace` 取消時即時失效排隊中的舊編輯回呼。
    - 僅於無介面模式（`TF_TMF_UIELEMENTENABLEDONLY`）採納 `BeginUIElement` 隱藏旗標（完整保留 `ITfUIElement::Show` 契約），避免第三方遊戲覆蓋層或遠端桌面掛鉤劫持桌面候選視窗。
    - 於 `ITfKeyEventSink::OnSetFocus(TRUE)` 對稱恢復進行中的候選窗與浮動組字窗、跨螢幕移動視窗時驗證游標座標所屬顯示器、忽略停用或唯讀輸入欄（`KEYBOARD_DISABLED`／`TF_SD_READONLY`）的異常 `OPENCLOSE=0`／`INPUTMODE_CONVERSION` 切換（同時完整保留工作列「中／英」按鈕切換）、於 `OnCompositionTerminated` 直接寫出尚未沖刷的非同步送出文字，並自 `KeyKeyTSF64.dll` 完全移除 `AttachThreadInput` 匯入以杜絕 Windows Defender `Wacatac.B!ml` 誤判隔離及 64 位元 COM `CLSID` 遺失。
    - 解除 `KeyKeyUIHost` 300 毫秒前景監控對 `ApplicationFrameWindow` 的單一視窗類別限制、加入冷啟動短輪詢等待，並延長熱更新系統匣代理釋放等待。
- **系統級原子檔案寫入（SSOT）與 SQLite／混合輸入核心強化：**
  - 統一 Rust（`atomic_io.rs`）與 C#（`PlistStore.WriteTextAtomic`）所有設定檔、自訂 `.cin`、`.klm`、詞庫匯出與重載標記之原子寫入流程，防止並發讀取到半寫入檔案。
  - 修正 SQLite 延遲寫入佇列於超限前先合併同鍵計數並於淘汰後對齊快取、以儲存戳記夾持唯讀世代驗證，以及「混合輸入」簡體輸出（TC2SC）與穿過按鍵後的二元語境及數字標點狀態重置。
- **升級方式：** 已安裝舊版本的用戶可透過浮動語言列齒輪圖示的 **「檢查更新...」**（或 **「偏好設定 -> 關於 -> 檢查更新」**）一鍵升級，或直接執行 `KeyKeyWin-Setup-1.1.1.exe`（完整保留 `%APPDATA%\KeyKey` 個人詞庫與設定）。

### English

- **Comprehensive Fix for Intermittent Chinese Candidate Window Disappearance & Mode Lockouts:**
  - **Live `.cin` Prefix-Gap Continuity & Dead-Key Guard (`RelaxHK`, `NewYale`, and `ComposeWhileTyping` tables):** Intermediate phonetic prefixes with zero exact entries (such as `che` -> `cheu` -> `cheun` -> `cheung` and `je` -> `jeu` -> `jeun` -> `jeung`) now surface shortest-key prefix completions instead of closing the candidate window mid-word; pressing invalid non-prefix keys (idle `i`/`q`/`r`/`v`/`z` in `RelaxHK` or dead extensions like `ngo` + `q`) beeps in place while preserving any open candidate panel instead of silently swallowing up to 20 keys.
  - **Windows 11 TSF & Multi-Process UIHost Hardening:**
    - Refreshes `GUID_PROP_INPUTSCOPE` zero-lock on every non-own `OnEndEdit` (even when `selChanged == FALSE` on empty-to-empty Chromium tab switches), and scrubs preedit text via asynchronous `EndComposition` when password scope is detected inside a read-only callback.
    - Presents `CandidateWindow` synchronously when hosts defer edits (`TF_S_ASYNC`) while keeping generation-checked callback refinement and immediately cancelling queued edits on explicit `Esc`/`Backspace`.
    - Restricts `BeginUIElement` `*pbShow = FALSE` suppression strictly to `TF_TMF_UIELEMENTENABLEDONLY` hosts (preserving explicit `ITfUIElement::Show` calls) so third-party desktop overlays or RDP hooks cannot hide desktop candidate windows.
    - Symmetrically restores active composition popups in `ITfKeyEventSink::OnSetFocus(TRUE)`, validates multi-monitor stale caret rects in `fallbackCaretRect()`, ignores transient `OPENCLOSE = 0` / `INPUTMODE_CONVERSION` flips on disabled or read-only contexts (`KEYBOARD_DISABLED` / `TF_SD_READONLY`, preserving Taskbar `中`/`英` toggles), flushes `m_pendingCommitText` inside `OnCompositionTerminated`, removes `AttachThreadInput` completely from `KeyKeyTSF64.dll` (matching `KeyKeyTSF32.dll` to prevent Windows Defender `Wacatac.B!ml` false positives and 64-bit COM `CLSID` quarantine), removes the `ApplicationFrameWindow`-only child-PID gate in `KeyKeyUIHost`, polls briefly on cold `KeyKeyUIHost.exe` spawn, and settles shell tray COM proxies during hot-swap upgrades.
- **Unified Atomic Persistence SSOT & SQLite / BlendedMixed Core Hardening:**
  - Centralizes all durable Rust (`atomic_io.rs`) and C# (`PlistStore.WriteTextAtomic`) writes (`*.plist`, `.cin`, `.klm`, phrase exports, and `.keykey_reload_gen`) through extension-preserving sibling temp files and retry-bounded atomic replacement.
  - Coalesces SQLite dirty retry queues by key before eviction with post-eviction cache reconciliation, brackets local storage-stamp certification with read-only epoch validation, preserves unfiltered Traditional bigram context under TC2SC while invalidating stale context across passthrough input, and resets post-digit punctuation state on direct/repeat commits.
- **Upgrade Path:** Upgrade via **Floating Bar gear -> Check for Updates...** (or **Preferences -> About -> Check for Updates**) or run `KeyKeyWin-Setup-1.1.1.exe` directly while preserving `%APPDATA%\KeyKey` user data.

### 下載與校驗 / Downloads & Checksums

- **安裝及一鍵升級程式 / Recommended Installer & Upgrader:** `KeyKeyWin-Setup-1.1.1.exe` (Windows 11 x64 + WOW64)
- **免安裝便攜版 / Portable Archive:** `KeyKeyWin-Portable-1.1.1-win11.zip`
- **SHA-256 校驗碼 / Checksums:** `SHA256SUMS.txt`

KeyKeyWin created by Keith Li, follow me on [LinkedIn](https://www.linkedin.com/in/keithlihk/) or [keithli.com](https://keithli.com/). MIT License.

**Full Changelog**: https://github.com/keithligh/KeyKeyWin/compare/v1.1.0...v1.1.1
