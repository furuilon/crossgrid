# CrossGrid

[English](../../README.md) · [简体中文](../../README.zh-CN.md) · [參與貢獻](../../CONTRIBUTING.md)

Python 專案宣告支援的作業系統，有沒有對應的測試工作？CrossGrid 讀取專案中宣告的支援範圍和 GitHub Actions 執行環境，也列出平台限定的測試跳過條件，以及值得查核的原始碼位置，例如只在特定系統提供的 API。

## 安裝

需要 Python 3.11 以上。從 CrossGrid 原始碼目錄安裝，pip 會一併安裝 PyYAML。

```console
python -m pip install .
crossgrid --version
```

## 掃描專案

切換到要檢查的 Python 專案根目錄，再執行：

```console
crossgrid . --html crossgrid.html --json crossgrid.json --sarif crossgrid.sarif
```

沒有作業系統宣告時，可使用 `crossgrid . --platform windows --platform linux` 指定要對照的平台。輸出路徑需各不相同。報告預設不會覆寫既有檔案，再次掃描時可另選檔名。分享前請確認報告中的檔名和證據文字適合公開。

- `0`：沒有達到 `--fail-on` 所設門檻的項目。
- `1`：至少有一項達到門檻。預設門檻是 `error`，也可設為 `warning` 或 `review`。
- `2`：掃描或寫入報告時發生錯誤。

掃描只分析檔案，無須執行目標專案的程式或工作流程。找到 runner 只代表工作流程中有可辨識的測試設定。複雜的矩陣運算式或可重用的工作流程可能無法解析，仍要到目標環境執行測試。

授權採用 [MIT](../../LICENSE)。
