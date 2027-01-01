# 權限與存取控制

本專案使用 GitHub 管理原始碼，由 Cloudflare Workers Builds 自動建置並透過 Workers Static Assets 發布靜態網站。Codex 透過 GitHub 連接器維護程式碼，透過 Cloudflare MCP 查詢建置紀錄與部署狀態。

日常維護請遵循 [AGENTS.md](AGENTS.md)。重建環境或核對授權時，依第 3 至 6 節逐項確認。預覽失敗時，可先從[第 7 節](#7-已知問題與排查方式)判斷問題發生在哪個階段。

## 1. 系統架構

```mermaid
flowchart TD
    A[Codex] -->|GitHub 連接器| B[開發分支]
    B -->|建立或更新| C[Pull Request]
    B -->|推送觸發 Workers Builds| D[Cloudflare 預覽網站]
    D -->|回報預覽連結| C
    C --> E[專案擁有者審核]
    E -->|核准並合併| F[GitHub main]
    F -->|觸發 Workers Builds| G[Cloudflare 正式網站]
    A -->|Cloudflare MCP 唯讀查詢| H[建置紀錄與部署狀態]
    D -.-> H
    G -.-> H
```

推送開發分支後，Cloudflare 便可開始建置。PR 用來集中呈現變更、預覽連結與審核意見。當擁有者合併 PR，`main` 的新提交會觸發正式部署。

## 2. 權限分工

| 存取方式 | 使用目的 | 權限層級與範圍 |
| --- | --- | --- |
| GitHub 連接器 | 修改程式碼、建立分支與 PR | 指定儲存庫的內容與 PR 讀寫 |
| Cloudflare Workers & Pages GitHub App | 取得程式碼、接收推送事件、回報部署結果 | 由 GitHub App 定義，建議限制安裝範圍 |
| Cloudflare Build Token | 供 Workers Builds 執行 Wrangler 部署 | 可以寫入部署目標 |
| Cloudflare MCP Token | 供 Codex 辨識身分、查詢建置狀態及日誌 | 使用者資料及 Workers 中繼資料唯讀 |
| GitHub 專案擁有者 | 審核、合併、管理儲存庫及授權 | 專案管理 |

### 直接操作與間接部署

Cloudflare MCP 唯讀只限制透過該連線發出的請求。開發分支包含網站內容、套件設定及 Wrangler 設定，推送這些檔案仍會讓 Workers Builds 使用自己的部署權限執行建置。

| 操作 | Agent 的操作邊界 |
| --- | --- |
| 透過 MCP 查閱建置結果 | 可以 |
| 透過 MCP 直接修改或部署 Worker | 唯讀權限不允許 |
| 推送開發分支並觸發預覽 | 可在已授權的工作範圍內執行 |
| 修改建置命令、部署設定或工作流程 | 先取得擁有者明確授權 |
| 合併 PR、啟用自動合併、直接推送至 `main` | 依專案規範，Agent 不執行 |

專案規範與平台限制應分開核對。僅憑 MCP 的唯讀權限或 `AGENTS.md`，無法判定 GitHub 是否會攔截直接推送。需要平台強制執行時，由擁有者檢查分支規則、例外名單與實際提交身分。

## 3. GitHub 連接器

### 3.1 用途

Codex 可查閱原始碼與 PR、建立開發分支、提交授權範圍內的修改，以及建立或更新 PR。查詢 Cloudflare 建置結果時，先從 PR 取得目標提交與對應的部署紀錄。

### 3.2 所需權限

| Repository permission | Access | 用途 |
| --- | --- | --- |
| Contents | Read and write | 讀取檔案、建立分支及提交修改 |
| Pull requests | Read and write | 查閱、建立及更新 PR |
| Metadata | Read | 取得儲存庫基本資訊 |

這張表列出日常工作的 GitHub API 權限。連接器實際取得的權限由 GitHub App 與授權身分決定。建議將 Repository access 限制為 `gacha-cost`，不因維護靜態網站而擴大至其他儲存庫。

### 3.3 維護與審核流程

1. 開始前核對 `main`、目標分支及現有 PR。新工作從最新的 `main` 建立分支，既有 PR 的修正提交至原分支。
2. 推送前檢查差異。儲存庫與預覽網址可能公開，不提交憑證、私人資料、完整日誌或本機設定。
3. 推送後核對最新提交的建置狀態及預覽網址，向擁有者說明修改範圍、驗證結果及未驗證的部分。
4. 由擁有者審核並決定是否合併。優先使用 Squash and merge，保留 GitHub 其他合併方式。Agent 不強制推送，也不代替擁有者核准 PR。

### 參考資料

- GitHub API [建立分支](https://docs.github.com/en/rest/git/refs)、[讀寫儲存庫檔案](https://docs.github.com/en/rest/repos/contents)、[管理 Pull Request](https://docs.github.com/en/rest/pulls/pulls)
- GitHub [分支保護與審核要求](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-protected-branches/about-protected-branches)

## 4. Cloudflare GitHub App

### 4.1 用途

Cloudflare 透過官方 GitHub App 連接儲存庫，接收分支更新、取得對應提交的程式碼，並在 PR 上回報建置狀態和預覽連結。這套流程使用 Workers Builds，無須另外建立 GitHub Actions 工作流程。

### 4.2 授權設定

| 項目 | 建議設定 |
| --- | --- |
| GitHub App | Cloudflare Workers & Pages |
| Repository access | Only select repositories |
| Repository | `gacha-cost` |

安裝 App 時決定可以存取哪些儲存庫。首次連接時，還需要使用有權存取該儲存庫的 GitHub 身分授權。若 Cloudflare 找不到儲存庫，應分別確認這兩項設定。

### 4.3 部署設定

| 項目 | 專案設定 |
| --- | --- |
| Production branch | `main` |
| Build command | 留空，網站使用現成的靜態檔案 |
| Deploy command | `npx wrangler deploy` |
| Preview command | `npx wrangler preview` |
| Builds for Preview branches | 啟用 |
| Preview URLs | 啟用 |
| Root directory | `/` |
| Static assets directory | `./docs` |

預覽分支建置和預覽網址是兩個獨立開關。前者控制是否執行建置，後者控制預覽網址是否可用。Wrangler 還要求分支內的 `wrangler.jsonc` 包含頂層 `previews` 區塊。以下為相關欄位節錄，修改時保留其餘設定。

```json
{
  "previews": {},
  "assets": {
    "directory": "./docs"
  }
}
```

本專案沿用頂層靜態檔案設定，因此預覽區塊可以留空。根目錄的維護文件不會隨 `docs` 發布到網站，但仍可從公開儲存庫讀取。

### 參考資料

- Cloudflare [GitHub 整合與授權](https://developers.cloudflare.com/workers/ci-cd/builds/git-integration/github-integration/)
- Cloudflare [Workers Builds 設定](https://developers.cloudflare.com/workers/ci-cd/builds/configuration/)
- Cloudflare [Wrangler 預覽設定](https://developers.cloudflare.com/workers/previews/configuration/#wrangler-configuration-file)

## 5. Cloudflare Build Token

### 5.1 用途

Workers Builds 在建置環境中執行 Wrangler，使用 Build Token 將檔案上傳至預覽或正式環境。若能從 GitHub 取得程式碼，卻在上傳或部署時收到授權錯誤，才需要依該次日誌檢查部署身分。

### 5.2 Token 類型與管理位置

Cloudflare 官方文件目前列出 Workers Builds 支援 **User API Token**。在 Worker 的 **Settings → Builds → API token** 確認建置系統使用哪一組部署憑證。這組憑證與第 6 節的 MCP 診斷憑證應分開管理。

### 5.3 官方自動建立的預設權限

下表列出在 Workers Builds 選擇 **Create new token** 時，官方文件記載的預設授權。現有 Token 的實際政策仍須由擁有者核對。

| Scope | Permission | Access | 授權內容 |
| --- | --- | --- | --- |
| Account | Account Settings | Read | 讀取帳號設定 |
| Account | Workers Scripts | Edit | 上傳及更新 Worker |
| Account | Workers KV Storage | Edit | 管理 KV 儲存資源 |
| Account | Workers R2 Storage | Edit | 管理 R2 儲存資源 |
| Zone | Workers Routes | Edit | 管理該帳號所有網域區域的 Worker 路由 |
| User | User Details | Read | 讀取使用者基本資料 |
| User | Memberships | Read | 查詢使用者所屬帳號及成員資格 |

官方預設值涵蓋多種部署情境。依新版角色對照，`Workers Scripts Edit` 對應 Workers 產品層級的 `Editor`。本專案目前發布靜態檔案，沒有直接存取 KV 或 R2，也沒有在部署時管理自訂網域。上表不代表每一項都是本站的最低需求。

### 5.4 管理原則

- Build Token 由部署系統使用，不提供給 Agent 作為 MCP 認證，也不寫入 GitHub 儲存庫或網站程式碼。
- 只有在日誌指出部署身分或資源授權有問題時，才請擁有者核對相關權限。讀取日誌失敗本身不足以判定部署憑證失效。
- 調整部署權限前，先列出會影響的資源與驗證方式。先驗證分支預覽，再於擁有者核准的正式發布時確認正式部署。不要為測試權限而直接部署至正式站。

### 參考資料

- Cloudflare [Build Token 類型及預設權限](https://developers.cloudflare.com/workers/ci-cd/builds/configuration/)
- Cloudflare [Workers 角色、適用範圍與新舊權限對照](https://developers.cloudflare.com/workers/authorization/workers/)

## 6. Cloudflare MCP Token

### 6.1 用途

Codex 透過 Cloudflare MCP 查詢 Worker 設定、建置歷史、部署狀態與日誌。診斷 PR 預覽時，可從 GitHub 的 Cloudflare 回報取得建置識別碼，再查出失敗的命令和錯誤訊息。

### 6.2 Token 類型與建立方式

1. 前往 [Cloudflare 使用者 API Tokens](https://dash.cloudflare.com/profile/api-tokens)，或在控制台進入 **User settings → API credentials → API tokens**。
2. 建立 **User API Token**，選擇 **Start from scratch**。先新增 Account policy，範圍只包含部署本站的 Cloudflare 帳號。
3. 在同一顆 Token 下選擇 **Add new policy → User policy**，加入使用者身分查詢權限。Account policy 內的 `Access: Users` 屬於 Zero Trust，無法替代 `User Details`。
4. 依下一節核對兩份政策。由擁有者將 Token 存入私人設定，勿將 Token 值貼到對話、PR 或日誌。

Workers Builds API 要求請求代表一名 Cloudflare 使用者。Account API Token 即使能讀取 Worker 設定，呼叫 Builds API 仍會收到 `Invalid token`。遇到這種情形，擴大 Account API Token 的授權無法解決身分類型問題。

### 6.3 本專案實測成功的權限組合

| Policy | Product | Permission | 用途 |
| --- | --- | --- | --- |
| Account | Workers | Metadata Read-Only | 查詢 Worker 設定、建置狀態及日誌 |
| User | User Details | Read | MCP 初始化時辨識使用者 |

Workers 產品層級涵蓋所選帳號內的所有 Workers。`Specified Workers` 僅涵蓋選定的 Worker。兩者的權限名稱相近，適用範圍不同。本專案驗證過上表組合，尚未證明所有更窄的組合都不可行。

### 6.4 查詢操作與權限依據

以下路徑以 Cloudflare API 的 `/client/v4` 為起點。`{account_id}` 代表帳號，`{script_tag}` 代表 Worker 的識別碼，`{build_uuid}` 代表單次建置。

| 功能 | GET 路徑 | 本專案採用的權限 |
| --- | --- | --- |
| [辨識使用者](https://developers.cloudflare.com/api/user/methods/get/) | `/user` | User Details Read |
| [查詢 Worker 網址及預覽開關](https://developers.cloudflare.com/api/workers/legacy/scripts/subdomain/methods/get/) | `/accounts/{account_id}/workers/scripts/{script_name}/subdomain` | Workers Metadata Read-Only |
| [建置歷史](https://developers.cloudflare.com/api/builds/methods/list/) | `/accounts/{account_id}/builds/workers/{script_tag}/builds` | Workers Metadata Read-Only |
| [單次建置狀態](https://developers.cloudflare.com/api/builds/methods/get/) | `/accounts/{account_id}/builds/builds/{build_uuid}` | Workers Metadata Read-Only |
| [單次建置日誌](https://developers.cloudflare.com/api/builds/methods/logs/) | `/accounts/{account_id}/builds/builds/{build_uuid}/logs` | Workers Metadata Read-Only |

Cloudflare MCP 使用 User API Token 初始化時會查詢 `/user` 與 `/accounts`。若目標是 PR 預覽，應核對該分支的 Preview 建置紀錄。一般建置清單可能只顯示正式部署，不能據此判定分支沒有建置。

### 6.5 Codex 設定

Windows 使用者設定檔的預設位置為 `%USERPROFILE%\.codex\config.toml`。本專案使用固定 HTTP 標頭。以下僅為範例，`<CLOUDFLARE_API_TOKEN>` 是佔位文字。

```toml
[mcp_servers.cloudflare]
url = "https://mcp.cloudflare.com/mcp"
http_headers = { Authorization = "Bearer <CLOUDFLARE_API_TOKEN>" }
```

`Bearer` 與 Token 之間保留一個空格。此方式會在本機以明文儲存憑證，應限制設定檔的讀取權限。不要把含有實際值的設定放進專案，也不要在檢查連線時輸出完整標頭。

載入設定後，先呼叫 `whoami` 確認身分類型為 `user`，再查詢目標建置。身分驗證成功只證明可以辨識呼叫者，仍需分別確認建置狀態與日誌可讀。

### 6.6 唯讀診斷的權限邊界

| 操作 | 上述 MCP Token 是否授權 |
| --- | --- |
| 查詢 Workers 設定 | 是 |
| 讀取建置日誌與部署狀態 | 是 |
| 讀取使用者基本資訊 | 是 |
| 讀取 Worker 原始碼 | 否 |
| 直接讀取 Secret 值 | 否 |
| 修改 Workers 設定、部署或刪除 Worker | 否 |
| 修改 DNS 或管理 API Token | 否 |

日誌仍可能包含建置命令輸出的敏感資訊。交付診斷結果時只摘錄必要的錯誤訊息，先移除憑證及私人資訊。

### 參考資料

- Cloudflare [建立 API Token](https://developers.cloudflare.com/fundamentals/api/get-started/create-token/)與 [Workers Builds API 身分要求](https://developers.cloudflare.com/workers/ci-cd/builds/api-reference/)
- Cloudflare [MCP 認證及故障排查](https://developers.cloudflare.com/agents/model-context-protocol/cloudflare/servers-for-cloudflare/)與 [MCP 身分查詢實作說明](https://github.com/cloudflare/mcp/blob/main/AGENTS.md)
- OpenAI [Codex MCP 設定](https://developers.openai.com/codex/mcp/)

## 7. 已知問題與排查方式

以下為本站實際遇到的案例。相同的 HTTP 狀態碼可能有不同原因，先確認失敗發生在哪個步驟。

| 失敗階段與現象 | 本次原因 | 處理及驗證方式 |
| --- | --- | --- |
| MCP 啟動時出現 `403 Forbidden` | User API Token 缺少使用者資料讀取權限 | 在原 Token 加入 User policy 的 User Details Read，確認 MCP 可載入且 `whoami` 回傳使用者身分。 |
| 能讀取 Worker 設定，但建置狀態與日誌回傳 `401 Invalid token` | 使用 Account API Token 查詢 Workers Builds | 改用 User API Token，對同一筆建置重查狀態與日誌。 |
| `npx wrangler preview` 回報缺少 `previews` 區塊 | 實際建置的分支沒有必要設定 | 在該分支的 `wrangler.jsonc` 頂層新增 `"previews": {}`。推送後核對新提交的部署結果。 |

### 如何確認預覽修正生效

1. 從 PR 取得最新提交的 SHA。核對 Cloudflare 回報中的分支及提交，避免將前一次成功的預覽誤認為新版本。
2. 若建置失敗，以對應的建置識別碼讀取日誌，找出失敗命令與直接原因。若日誌本身無法讀取，先處理診斷權限，暫不判定部署失敗原因。
3. 若日誌同時出現快取警告與成功訊息，核對最終建置狀態和部署結果。本次 PR #3 曾出現相依套件快取上傳失敗，但預覽部署成功。
4. 向審核者提供最新提交的預覽連結。分開說明建置是否成功、是否取得預覽網址，以及是否實際開啟和檢查頁面。無法開啟時明確列出尚未驗證的部分。

## 8. 驗證紀錄

驗證日期為 2027-01-01。案例為 [PR #3 的預覽修正](https://github.com/SoraKotori/gacha-cost/pull/3)，以及 [PR #1](https://github.com/SoraKotori/gacha-cost/pull/1) 先前的兩次失敗紀錄。

| 驗證項目 | 結果與範圍 |
| --- | --- |
| GitHub 建立開發分支 | 成功，從 `main` 建立 `fix/cloudflare-preview` |
| GitHub 提交修改 | 成功，提交 Wrangler 預覽設定 |
| GitHub 建立 Pull Request | 成功，建立 PR #3 供人工審核 |
| Cloudflare MCP 身分驗證 | 成功，辨識為使用者身分 |
| MCP 讀取建置失敗日誌 | 成功，兩次 PR #1 建置皆缺少 `previews` 區塊 |
| Cloudflare 正式部署 | 既有 `main` 首頁曾部署成功，未以 PR #3 進行正式部署測試 |
| Cloudflare 分支預覽 | PR #3 建置及預覽部署成功 |
| GitHub 自動回報預覽連結 | 成功，Cloudflare 在 PR 回報對應提交與預覽網址 |
| 預覽頁面實際顯示及互動 | 當次執行環境無法直接開啟預覽網址，未驗證畫面與互動 |

這份紀錄描述當次測試範圍。部署設定或權限異動後，應以變更後的提交及當次建置重新驗證。
