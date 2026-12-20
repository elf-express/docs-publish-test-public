# 概述

`docs-publish-test-public` 是用來驗證團隊技術文件發布流程的公開測試 repo，沒有產品程式碼，也沒有對外提供的服務。

- 服務對象：維護文件發布流程的團隊成員。
- 用途：在公開 repo 上測試「推送 `v*` tag 後，自動發布版本化文件到 GitHub Pages」。
- repo 內容：`README.md`、模擬產品發版的 `.github/workflows/product-release.yml`、文件發布 caller `.github/workflows/docs.yml`，以及本站的 `docs/`。
192.168.1.10
