## KeyKey for Windows 11 v1.1.2

本版本以繁體中文與英文雙語發佈版本說明。
KeyKey for Windows 11 publishes bilingual Traditional Chinese and English release notes.

### 繁體中文

- **徹底消除 Caps Lock 隱形英文狀態、Caps Lock + Shift 雙重切換陷阱與 Shift + 空白鍵誤觸全形問題：**
  - **浮動語言列與工作列圖示即時顯示大寫鎖定 `[ A ]`：** 當未啟用「使用 Caps Lock 切換中／英文」且鍵盤開啟 Caps Lock 時，浮動語言列（標準與迷你模式）與系統工作列圖示會即時由高亮 `[ 中 ]` 切換為中性 `[ A ]`（並於切換視窗、密碼欄或跨應用程式焦點恢復時自動對齊），不再錯誤顯示 `[ 中 ]` 讓使用者誤以為中文選字視窗消失；點擊 `[ A ]` 時亦不會陷入 `[ A ] <-> [ 英 ]` 英文死循環，而是顯示清楚提示引導按鍵盤 Caps Lock 恢復中文輸入。
  - **消除 Caps Lock + Shift 2x2 英文模式陷阱：** 當啟用「使用 Shift 鍵切換中／英文」且 Caps Lock 已開啟時，單按 Shift 不會於 Caps Lock 底下暗中將模式翻轉為「英」，確保關閉 Caps Lock 後立即回到中文輸入（若原本處於 `[ 英 ]` + Caps Lock，單按 Shift 仍可清除英文鎖定）。
  - **「使用 Shift + 空白鍵切換全形／半形」改為預設停用（可選啟用）並加入按住 Shift 連打防護：** 於「偏好設定 -> 一般」新增「使用 Shift + 空白鍵切換全形／半形」勾選項（預設停用，右鍵選單與浮動列「半／全」按鈕隨時可用），避免打字時 `Shift + I -> Space` 誤吞空白鍵並意外切入全形英數；即使手動啟用該快速鍵，同一輪按住 Shift 鍵輸入字母後緊接按空白鍵亦不會誤觸全形切換。
- **升級方式：** 已安裝舊版本的用戶可透過浮動語言列齒輪圖示的 **「檢查更新...」**（或 **「偏好設定 -> 關於 -> 檢查更新」**）一鍵升級，或直接執行 `KeyKeyWin-Setup-1.1.2.exe`（完整保留 `%APPDATA%\KeyKey` 個人詞庫與設定）。

### English

- **Eliminate Stealth Caps Lock English State, Caps Lock + Shift 2x2 Trap & Accidental Shift + Space Full-Width Triggers:**
  - **Honest `[ A ]` Caps Lock Indicator on Floating Bar & Taskbar:** When "Caps Lock toggles Chinese / English" is OFF and hardware Caps Lock is active, both the Floating Bar (Normal and Mini Mode) and Taskbar tray badge immediately switch from highlighted `[ 中 ]` to neutral `[ A ]` (reconciling across focus changes, password fields, and cross-app toggles) instead of falsely displaying `[ 中 ]` while Chinese composition is paused. Clicking `[ A ]` clears any underlying English latch and displays a clear tooltip instead of looping between `[ A ]` and `[ 英 ]` (with zero synthetic key injection).
  - **Break the Caps Lock + Shift 2x2 Trap:** When "Shift toggles Chinese / English" is enabled and Caps Lock is ON in Chinese mode, a bare Shift tap no longer silently flips the underlying mode into English underneath Caps Lock, so turning Caps Lock OFF immediately returns to Chinese (while tapping Shift from `[ 英 ]` + Caps Lock still clears the English latch).
  - **Opt-In `Shift + Space` Full-Width Toggle (Default OFF) + Modifier-Hold Rollover Guard:** Adds **"Shift + Space toggles Full / Half Width"** (`ToggleFullWidthWithShiftSpace`, default `false`) in **Preferences -> General**, dynamically registering the TSF preserved key and showing `(Shift+Space)` in the popup menu only when enabled. Even when enabled, pressing `Space` during the same `Shift` hold after typing a shifted character (such as `Shift + I -> Space`) inserts a normal space instead of hijacking into Full-Width mode.
- **Upgrade Path:** Upgrade via **Floating Bar gear -> Check for Updates...** (or **Preferences -> About -> Check for Updates**) or run `KeyKeyWin-Setup-1.1.2.exe` directly while preserving `%APPDATA%\KeyKey` user data.

### 下載與校驗 / Downloads & Checksums

- **安裝及一鍵升級程式 / Recommended Installer & Upgrader:** `KeyKeyWin-Setup-1.1.2.exe` (Windows 11 x64 + WOW64)
- **免安裝便攜版 / Portable Archive:** `KeyKeyWin-Portable-1.1.2-win11.zip`
- **SHA-256 校驗碼 / Checksums:** `SHA256SUMS.txt`

KeyKeyWin created by Keith Li, follow me on [LinkedIn](https://www.linkedin.com/in/keithlihk/) or [keithli.com](https://keithli.com/). MIT License.

**Full Changelog**: https://github.com/keithligh/KeyKeyWin/compare/v1.1.1...v1.1.2
