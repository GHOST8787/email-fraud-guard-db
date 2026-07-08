**繁體中文** | [English](./README.en.md)

# Email Fraud Guard — Database

> 📅 專案開始：2026-03

Email Fraud Guard Chrome Extension 的白名單／黑名單資料庫。

Extension 會透過 GitHub Releases API 自動檢查更新，靜默下載最新版 DB。

## 檔案說明

| 檔案 | 說明 |
|------|------|
| `whitelist.json` | 已驗證的官方機構網域 + 機構名稱列表 |
| `blacklist.json` | 已知詐騙網域 + 可疑 regex patterns |
| `version.json` | 版本號（YYYYMMDD 格式） |

## 更新方式

1. 修改 `whitelist.json` 或 `blacklist.json`
2. 更新 `version.json` 的版本號
3. 建立新的 GitHub Release，附上三個檔案作為 assets

## Release 建立指令

```bash
# 建立 tag
git tag v20260322
git push origin v20260322

# 在 GitHub 建立 Release 並上傳檔案
# → Releases → Draft a new release → 選 tag → 上傳 3 個 json 檔
```
