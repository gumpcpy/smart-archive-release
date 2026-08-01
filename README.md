# Smart Archive · Release

本倉庫**只存放可安裝更新包**（tarball + `latest.json`）。  
完整源碼與文件在 private 倉庫，不對外開放。

## 最新版本

見根目錄 [`latest.json`](./latest.json)。

| 欄位 | 說明 |
|------|------|
| `version` | 如 `v0.2.3` |
| `tarball` | `dist/` 下檔名 |
| `sha256` | 校驗和 |
| `downloadUrl` | GitHub Release 附件 URL（若已建立 Release） |

## 客戶端更新（規劃）

管理後台讀取：

`https://raw.githubusercontent.com/gumpcpy/smart-archive-release/main/latest.json`

再下載對應 tarball（或 Releases 附件）。

## 維護者

在 monorepo 根目錄：

```bash
bash scripts/publish-release.sh --version 0.2.4
# 或經 ship：
bash scripts/ship.sh --bump patch --release --push -m "release"
```
