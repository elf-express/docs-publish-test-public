# 開發與執行

本 repo 沒有產品程式碼，因此沒有應用程式的安裝、啟動與測試步驟。這裡只說明文件站的本機建置。

## 環境需求

- Docker。Node 版本讀 `docs/.nvmrc`，pnpm 版本讀 `docs/package.json` 的 `packageManager`，都在容器內使用，不需要在主機安裝。

## 建置文件

在專案根目錄執行：

```sh
docker run --rm -v "$PWD":/w -w /w -e PNPM_CONFIG_STORE_DIR=/tmp/pnpm-store \
  "node:$(cat docs/.nvmrc)-alpine" sh -euc '
  npm install -g "$(node -p "require(\"./docs/package.json\").packageManager")" >/dev/null
  pnpm --dir docs install --frozen-lockfile
  pnpm --dir docs exec vitepress build'
```

成功時指令結束碼為 0，並產生 `docs/.vitepress/dist/`（已被 `.gitignore` 排除，不提交）。

## 預覽

```sh
docker run --rm --init -p 127.0.0.1:4173:4173 -v "$PWD":/w -w /w "node:$(cat docs/.nvmrc)-alpine" node docs/node_modules/vitepress/bin/vitepress.js preview docs --host 0.0.0.0
```

開啟 `http://127.0.0.1:4173/`，能看到五個章節並能搜尋，即表示建置結果可用。
