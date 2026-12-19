# 部署

本 repo 沒有需要部署的服務。發布的內容有兩項，都由推送 `v*` tag 觸發：

1. 模擬產品發版：`product-release.yml` 建立 GitHub Release。
2. 技術文件：`docs.yml` 呼叫共用 workflow，建置後推送到 `gh-pages` 分支，並要求 GitHub Pages 建置。

## 公開站網址

`https://elf-express.github.io/docs-publish-test-public/`；各版本在 `<tag>/` 之下，有穩定版後才有 `latest/`。

## 首次發布

1. 在 `release` 上建立並推送第一個 `v*` tag（發版流程每一步先取得確認）。共用 workflow 會建立 `gh-pages`，此時預期只有「Pages 尚未啟用」的警告。
2. 到 Settings → Pages，來源選 Deploy from a branch、`gh-pages`、`/ (root)`。
3. 到 Actions 選 Publish documentation，用 `workflow_dispatch` 填入同一個 tag 重跑，補建 Pages。
4. 確認 `gh-pages` 沒有分支保護。

## 回復上一版

每個版本發布在各自的 `<tag>/` 路徑，舊版不會被覆蓋；本 repo 沒有其他需要回復的部署。
