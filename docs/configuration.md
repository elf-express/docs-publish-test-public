# 設定與 API

本 repo 沒有應用程式設定，也沒有 API。以下為文件發布相關的設定。

## `docs.yml` 的輸入

| 項目 | 值 | 說明 |
| -- | -- | -- |
| `project` | `docs-publish-test-public` | 專案代號，小寫英數字，以單一連字號分隔。 |
| `name` | `docs-publish-test-public` | 站台顯示名稱，單行。 |
| `DOCS_INTERNAL_DOMAINS` | 組織 secret | 內部網域清單，供洩漏掃描比對；未設定會阻擋發布。 |

權限只有 `contents: write`（推送 `gh-pages`）與 `pages: write`（要求 Pages 建置）。

## 文件站

- `DOCS_BASE`：建置時的網址根路徑，由共用 workflow 依版本設定，本機預設為 `/`。
- `docs/leak-allowlist.txt`：洩漏掃描的允許清單，目前沒有任何項目。
