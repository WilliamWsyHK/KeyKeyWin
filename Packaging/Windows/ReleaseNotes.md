## KeyKey for Windows 11 v1.1.3

本版本以繁體中文與英文雙語發佈版本說明。
KeyKey for Windows 11 publishes bilingual Traditional Chinese and English release notes.

### 繁體中文

- **混合輸入（`BlendedMixed`）支援精準倉頡碼後的 3–4 碼字根前綴補完：**
  - 在「混合輸入（倉頡＋粵語＋英譯）」中，即使已輸入的 3–4 個倉頡字根已有精準匹配字（例如輸入 `rrr` 已對應 `#1 品`），候選窗亦會在保留 `#1` 精準倉頡字與粵語／英譯候選順序的前提下，於 `EN` 之前補上最多 12 個 `BIG5-HKSCS` 雙代倉頡前綴候選與剩餘字根提示（如 `喿 (+木)`、`𠻝 (+竹)`、`嘽 (+十)`、`碞 (+口)`、`㗊 (+口)`、`㗁 (+尸)`、`喦 (+山)`、`嵒 (+山)`），同時保留 `Space` 送出 `#1`、`Enter` 送出原始英文字串，以及獨立「倉頡三代／五代」原有的經典 Yahoo! KeyKey 精準配對行為。
- **偏好設定：修正「使用 Caps Lock 切換中／英文」與「啟動時初始模式」介面衝突（Issue #41）：**
  - 當勾選「使用 Caps Lock 切換中／英文」時，中／英文模式由鍵盤實體 Caps Lock 指示燈 1:1 決定（熄燈＝中文，亮燈＝英文）。「偏好設定 -> 一般」現會自動停用「啟動時初始模式」下拉選單並顯示清楚說明（同時完整保留您原先選擇的初始模式設定，日後取消勾選 Caps Lock 切換即可恢復）。
- **升級方式：** 已安裝舊版本的用戶可透過浮動語言列齒輪圖示的 **「檢查更新...」**（或 **「偏好設定 -> 關於 -> 檢查更新」**）一鍵升級，或直接執行 `KeyKeyWin-Setup-1.1.3.exe`（完整保留 `%APPDATA%\KeyKey` 個人詞庫與設定）。

### English

- **`BlendedMixed` Post-Exact `3–4`-Key Dual-Code Cangjie Prefix Completions:**
  - In **Blended Mixed (Cangjie + Cantonese + English)**, typing a `3–4`-key Cangjie sequence that already has an exact match (such as `rrr` -> `#1 品`) now also appends up to 12 deduplicated `BIG5-HKSCS` dual-code CJ3+CJ5 prefix completions with remaining-radical hints (such as `喿 (+木)`, `𠻝 (+竹)`, `嘽 (+十)`, `碞 (+口)`, `㗊 (+口)`, `㗁 (+尸)`, `喦 (+山)`, `嵒 (+山)`) strictly after Cantonese and English candidates and before trailing `EN`. Locked `#1` exact Cangjie selection (`Space`), raw ASCII commit (`Enter`), `BIG5-HKSCS` hygiene, and standalone Cangjie 3/5 classic exact matching remain completely unchanged.
- **Preferences UI Fix for Caps Lock Mode vs. Initial Input Mode (Issue #41):**
  - Because **"Caps Lock toggles Chinese / English"** binds Chinese/English 1:1 to the physical keyboard Caps Lock LED (`OFF = Chinese`, `ON = English`), **Preferences -> General** now non-destructively disables the **Initial Input Mode** dropdown and displays an inline explanation whenever Caps Lock toggling is enabled (preserving your saved Initial Input Mode choice in `.plist` if you later uncheck Caps Lock toggling).
- **Upgrade Path:** Upgrade via **Floating Bar gear -> Check for Updates...** (or **Preferences -> About -> Check for Updates**) or run `KeyKeyWin-Setup-1.1.3.exe` directly while preserving `%APPDATA%\KeyKey` user data.

### 下載與校驗 / Downloads & Checksums

- **安裝及一鍵升級程式 / Recommended Installer & Upgrader:** `KeyKeyWin-Setup-1.1.3.exe` (Windows 11 x64 + WOW64)
- **免安裝便攜版 / Portable Archive:** `KeyKeyWin-Portable-1.1.3-win11.zip`
- **SHA-256 校驗碼 / Checksums:** `SHA256SUMS.txt`

KeyKeyWin created by Keith Li, follow me on [LinkedIn](https://www.linkedin.com/in/keithlihk/) or [keithli.com](https://keithli.com/). MIT License.

**Full Changelog**: https://github.com/keithligh/KeyKeyWin/compare/v1.1.2...v1.1.3
