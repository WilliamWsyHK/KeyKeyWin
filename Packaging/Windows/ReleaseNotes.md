## KeyKey for Windows 11 v1.1.0

本版本以繁體中文與英文雙語發佈版本說明。
KeyKey for Windows 11 publishes bilingual Traditional Chinese and English release notes.

### 繁體中文

- **Windows 11、macOS 與 Ubuntu Linux 三平台統一 `v1.1.0` 里程碑版本：**
  - 將 KeyKeyWin、KeyKeyMac 與 KeyKeyLinux 正式對齊至統一版本號 `v1.1.0`，標誌三大桌面平台同步支援完整 12 種香港繁體中文輸入法與共同純 Rust 語言引擎。
  - **核心輸入體驗總覽（延續並整合 `v1.0.34` 至 `v1.0.38` 全部升級）：**
    - **「混合輸入（倉頡＋粵語＋英譯）」（`BlendedMixed`，徽章 `混`）：** 倉頡三代與香港五代雙碼自動合併（`igp`/`iogp` -> 應、`dlwv`/`dllv` -> 樓、`mwyl`/`mwsl` -> 面）、`64` 字元中英／數字／電郵／網址不斷碼連打（`tklau315@gmail.com`、`www.gov.hk`、`12:30`、`3.14`）、動態剩餘字根提示（`+金·倉`）、乾淨 `zx*` 前綴規則與上下文 Bigram `#2+` 排序。
    - **全域可選「英譯中／粵」開關（`EnableEnglishTranslation`，預設關閉）：** 啟用後可在智慧粵語、倉頡、速成（第 3 字母起）、五筆畫、漢語拼音及自訂 `.cin` 中即時離線查譯香港粵語／繁體詞彙，並支援 `CustomEnglishTranslation.txt` 自訂詞表。
    - **香港規範「漢語拼音」（`HanyuPinyin`，徽章 `拼`）：** 嚴格依《漢語拼音方案》全拼及香港教育局《常用字字形表》校訂字形與讀音（預設保留「智慧粵語（新耶魯）」不變）。
    - **Windows 11 TSF 與 SQLite 穩定性強化：** 非阻斷式 `InputScope` 偵測、`PRAGMA synchronous = NORMAL` 與 `.epoch` 快速路徑、候選窗 DirectWrite 度量快取，以及雙位元解除安裝修正。
- **升級方式：** 已安裝舊版本的用戶可透過浮動語言列齒輪圖示的 **「檢查更新...」**（或 **「偏好設定 -> 關於 -> 檢查更新」**）或直接執行下方 `KeyKeyWin-Setup-1.1.0.exe` 升級（完整保留 `%APPDATA%\KeyKey` 內的個人詞庫、自訂 `.cin` 碼表、自訂聯想詞表、自訂英譯詞表與偏好設定）。

### English

- **Unified `v1.1.0` Cross-Platform Milestone (Windows 11, macOS, and Ubuntu Linux):**
  - Aligns KeyKeyWin, KeyKeyMac, and KeyKeyLinux onto a single milestone version `v1.1.0`, marking full 3-OS parity across all 12 built-in Hong Kong Traditional Chinese input methods and the shared pure-Rust linguistic engine.
  - **Milestone Feature Summary (consolidating `v1.0.34` through `v1.0.38`):**
    - **`BlendedMixed` (`混合輸入`, badge `混`):** Seamless CJ3 + CJ5 HK dual-code merging (`igp`/`iogp -> 應`, `dlwv`/`dllv -> 樓`, `mwyl`/`mwsl -> 面`), `64`-character continuous ASCII/email/URL/alphanumeric token typing (`tklau315@gmail.com`, `www.gov.hk`, `12:30`, `3.14`), dynamic remaining-radical hints (`+金·倉`), clean `zx*` prefix handling, and context-aware `#2+` bigram ranking.
    - **Global Opt-In `EnableEnglishTranslation` (`英譯中／粵`, default off):** Offline English-to-Cantonese/Traditional candidates across Smart Cantonese, Cangjie, Quick (3rd letter onward), 5-Stroke, Hanyu Pinyin, and custom `.cin` tables, with optional `CustomEnglishTranslation.txt` overrides.
    - **Orthodox Hong Kong `HanyuPinyin` (`漢語拼音`, badge `拼`):** Full-syllable Putonghua Pinyin calibrated to Hong Kong EDB glyph and pronunciation standards (keeping Smart Cantonese NewYale untouched as default).
    - **Windows 11 TSF & SQLite Reliability:** Fail-open unconfirmed `InputScope` probing with zero-lock `OnEndEdit` refresh, `PRAGMA synchronous = NORMAL` + `.epoch` fast path, DirectWrite candidate measurement caching, and hardened dual-bitness uninstallation.
- **Upgrade Path:** Upgrade via **Floating Bar gear -> Check for Updates...** (or **Preferences -> About -> Check for Updates**) or run `KeyKeyWin-Setup-1.1.0.exe` directly while preserving `%APPDATA%\KeyKey` user data.

### 下載與校驗 / Downloads & Checksums

- **安裝及一鍵升級程式 / Recommended Installer & Upgrader:** `KeyKeyWin-Setup-1.1.0.exe` (Windows 11 x64 + WOW64)
- **免安裝便攜版 / Portable Archive:** `KeyKeyWin-Portable-1.1.0-win11.zip`
- **SHA-256 校驗碼 / Checksums:** `SHA256SUMS.txt`

KeyKeyWin created by Keith Li, follow me on [LinkedIn](https://www.linkedin.com/in/keithlihk/) or [keithli.com](https://keithli.com/). MIT License.

**Full Changelog**: https://github.com/keithligh/KeyKeyWin/compare/v1.0.38...v1.1.0
