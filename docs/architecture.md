# 架構

本 repo 沒有執行中的元件，也沒有相依服務或資料流，只有兩支由 `v*` tag 觸發的 GitHub Actions workflow。

| workflow | 作用 |
| -- | -- |
| `product-release.yml` | 推送 `v*` tag 後，用 `gh release create --verify-tag` 建立同名的 GitHub Release，說明文字為固定的模擬內容。 |
| `docs.yml` | 推送 `v*` tag 後呼叫團隊共用的文件發布 workflow，建置 `docs/` 並發布到 GitHub Pages；也可用 `workflow_dispatch` 填入既有 tag 重跑。 |

文件站用 VitePress 建置，內建本機搜尋，並以自訂切詞讓句中的中文詞也搜得到。
