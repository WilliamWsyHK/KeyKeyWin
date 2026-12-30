## 變更摘要
<!-- 簡要說明這個 PR 解決了什麼問題或新增了什麼功能 -->

- 相關 Issue：Fixes <!-- #123 或 keithligh/KeyKeyMac#10 -->

## 影響範圍
- [ ] 共用引擎與詞庫（`EngineRust/`、`DataTables/`、`Tools/BuildDatabase.py` — 會影響 Windows、macOS、Linux 三平台）
- [ ] Windows 11 原生介面、TSF 或安裝程式（`WindowsModern/`、`Packaging/Windows/`）
- [ ] 文件或測試

## 檢查清單
- [ ] 已閱讀 [`CONTRIBUTING.md`](https://github.com/keithligh/KeyKeyWin/blob/main/CONTRIBUTING.md)（[English](https://github.com/keithligh/KeyKeyWin/blob/main/CONTRIBUTING.en.md)），重大新模式或 `.plist`／FFI 變更已先在 Issue 對齊設計
- [ ] 未修改受保護的個人字表 `DataTables/Relaxhk.cin`
- [ ] 未手動修改發佈版本號或 `Packaging/Windows/ReleaseNotes.md`（由維護者發佈時統一更新）
- [ ] 已執行相關測試並確認通過：
  - `cargo test --manifest-path EngineRust/Cargo.toml`
  - （如適用）`ctest --test-dir build-x64 --output-on-failure`

## 測試紀錄
```text
<!-- 貼上測試通過摘要 -->
```

## 致謝與來源（選填）
<!-- 如本 PR 參考了其他貢獻者的 Issue、建議或原型，請在此註明以便於 Commit 與 Release Notes 公開致謝 -->
- 參考來源：<!-- 例如：Suggested by @username in keithligh/KeyKeyMac#10 -->
