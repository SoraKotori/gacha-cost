# Agent 維護規範

## 操作權限與審核

- 開始前核對 `main`、目標分支及相關 PR。新工作從最新的 `main` 建立分支，既有 PR 的修正提交到該 PR 的分支。保留其他人的修改。
- 可在授權範圍內修改檔案、執行測試、推送開發分支、建立或更新 PR，以及唯讀查詢部署結果。推送會觸發 Cloudflare 建置，預覽網址可能公開。提交前檢查差異，不要提交憑證、私人資料、完整日誌或本機設定。
- 不直接推送至 `main`，不強制推送，不代替專案擁有者核准、合併或啟用自動合併。合併方式由擁有者決定，優先採用 Squash and merge。這是操作規範，不能據此推定 GitHub 已啟用[分支保護](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-protected-branches/about-protected-branches)。
- 變更建置命令、部署設定、工作流程或本規範前，須取得專案擁有者針對該項變更的明確授權。帳號、Token、網域、授權及分支保護由擁有者管理。不可自行擴大權限或用正式部署代替預覽。

## 各服務的權限

| 使用者或服務 | 授權範圍與用途 | 官方依據 |
| --- | --- | --- |
| Agent 透過 GitHub 連接器 | 建議只授權本儲存庫。建立分支與提交檔案需要 Contents 讀寫，建立或更新 PR 需要 Pull requests 讀寫。這些是操作需求，實際授權以 GitHub App 為準。 | [分支](https://docs.github.com/en/rest/git/refs)、[檔案](https://docs.github.com/en/rest/repos/contents)、[PR](https://docs.github.com/en/rest/pulls/pulls) |
| Cloudflare Workers & Pages GitHub App | 建議用 Only select repositories 選取本儲存庫，供 Cloudflare 取得程式碼、追蹤提交並回報預覽結果。 | [GitHub 整合](https://developers.cloudflare.com/workers/ci-cd/builds/git-integration/github-integration/) |
| Cloudflare Workers Builds | 使用獨立的 User API Token 執行部署。更新既有 Worker 需要 Editor（舊稱 Workers Scripts Edit）。Cloudflare 自動建立的 Build Token 還可能涵蓋帳號設定、KV、R2、路由及使用者資訊。不要把這組部署憑證交給 MCP。 | [Build Token 預設權限](https://developers.cloudflare.com/workers/ci-cd/builds/configuration/)、[Workers 角色](https://developers.cloudflare.com/workers/authorization/workers/) |
| Agent 透過 Cloudflare MCP | 使用下列唯讀 User API Token 查詢設定與建置日誌。即使 MCP 只有讀取權限，推送 GitHub 分支仍可間接觸發部署。 | [MCP 認證](https://developers.cloudflare.com/agents/model-context-protocol/cloudflare/servers-for-cloudflare/)、[Builds API](https://developers.cloudflare.com/workers/ci-cd/builds/api-reference/) |

## Cloudflare MCP 唯讀診斷

本專案已驗證以下兩項政策可搭配使用。建立 **User API Token**，將 Account policy 限於網站所在的 Cloudflare 帳號。Workers 產品層級的讀取權限涵蓋該帳號內的所有 Workers。

| Policy | 權限 | 用途與官方依據 |
| --- | --- | --- |
| Account | Workers → Metadata Read-Only | 查詢 Worker 設定、[建置歷史](https://developers.cloudflare.com/api/builds/methods/list/)、[狀態](https://developers.cloudflare.com/api/builds/methods/get/)及[日誌](https://developers.cloudflare.com/api/builds/methods/logs/)。 |
| User | User Details → Read | 供 [Cloudflare MCP](https://github.com/cloudflare/mcp/blob/main/AGENTS.md) 初始化時查詢 [使用者身分](https://developers.cloudflare.com/api/user/methods/get/)。 |

使用 [Codex MCP 設定](https://developers.openai.com/codex/mcp/) 連線至 `https://mcp.cloudflare.com/mcp`。若使用 `http_headers`，Authorization 值為 `Bearer <TOKEN>`。實際值只存放在使用者端的私人設定，不在對話、PR 或日誌中顯示。

## 部署驗證與故障排查

1. 正式站追蹤 `main`，使用 `npx wrangler deploy`。開發分支使用 `npx wrangler preview`。靜態檔案目錄為 `./docs`。依 [Wrangler 預覽規格](https://developers.cloudflare.com/workers/previews/configuration/#wrangler-configuration-file)，即使沒有專屬設定，仍須在 `wrangler.jsonc` 頂層保留 `"previews": {}`。
2. 推送後，以 PR 最新提交的 SHA 核對 Cloudflare 回報。確認建置結果與預覽網址，避免引用前一次成功的部署。交付時附 PR 及預覽連結，分開說明部署結果和實際開啟網頁的驗證結果。
3. MCP 啟動時若遇到 403，先檢查 User Details Read。連線成功後用 `whoami` 確認身分類型。若 Workers Builds 回傳 401 Invalid token，先排查是否誤用 Account API Token。即使該 Token 可讀 Worker 設定，Builds API 仍要求使用者身分。
4. 讀取日誌遭拒只代表診斷受阻。若建置本身失敗，請在取得該次日誌後找出失敗命令及錯誤訊息，先核對分支設定，再判斷是否涉及部署權限。勿僅憑 MCP 認證錯誤更換 Build Token。
