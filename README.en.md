[繁體中文](./README.md) | **English**

# Email Fraud Guard — Database

> 📅 Project started: 2026-03

The whitelist / blacklist database for the Email Fraud Guard Chrome Extension.

The extension automatically checks for updates via the GitHub Releases API and silently downloads the latest DB.

## File descriptions

| File | Description |
|------|------|
| `whitelist.json` | List of verified official institution domains + institution names |
| `blacklist.json` | Known fraud domains + suspicious regex patterns |
| `version.json` | Version number (YYYYMMDD format) |

## How to update

1. Modify `whitelist.json` or `blacklist.json`
2. Update the version number in `version.json`
3. Create a new GitHub Release, attaching the three files as assets

## Release creation commands

```bash
# 建立 tag
git tag v20260322
git push origin v20260322

# 在 GitHub 建立 Release 並上傳檔案
# → Releases → Draft a new release → 選 tag → 上傳 3 個 json 檔
```
