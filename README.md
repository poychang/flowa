# Flowa

**Flowa** 是一套開發中的多人即時協作畫布，讓團隊在同一個空間中繪圖、整理想法與建立流程。目前提供本機可執行的多人版本、PWA 安裝與離線草稿；Azure 部署尚未實作。

## 名稱由來

`Flowa` 是由概念名稱 **FlowCanvas** 演化而來；其中 **Flow + Canvas** 分別代表：

- **Flow**：代表流程、思考脈絡，以及團隊討論的推進。
- **Canvas**：代表不受版面限制、可自由延伸的共同畫布。

這個名稱直接傳達 Flowa 的核心概念：**在畫布上共同討論流程，讓想法自然流動並逐步成形。**

> **Flowa — Where ideas flow into action.**

## 產品願景

Flowa 希望讓遠端與現場團隊不必在簡報、聊天訊息與紙本白板之間來回切換，就能透過一個跨裝置的視覺工作空間，共同完成腦力激盪、流程設計、系統架構討論與會議整理。

## 核心功能

首個可用版本（MVP）預計包含：

- 無限畫布的平移、縮放與框選操作
- 自由繪圖、文字、基本圖形、連接線與箭頭
- 可變更文字及圖形的顏色
- 流程圖節點的快速建立與連接
- 多人即時共同編輯與遠端游標
- 參與者名稱、顏色與連線狀態
- 分享連結與訪客加入
- 畫布自動儲存與重新連線同步
- PNG、SVG 或 JSON 匯出
- PWA 安裝、基本離線開啟與本機草稿
- 桌面、平板與觸控筆操作

詳細範圍、里程碑與驗收條件請參閱 [plan.md](./plan.md)。

## 低成本架構方向

Flowa 採本機儲存優先，單人繪圖、儲存與匯出由前端完成；多人模式才連線至房間轉送服務。不承諾雲端永久保存。PWA 已實作；以下雲端部署仍為規劃方向。

| 層級 | 技術與部署 | 責任 |
| --- | --- | --- |
| 前端 | React + TypeScript + Vite | 畫布 UI、同步整合與匯出 |
| 畫布 | Excalidraw | 繪圖、文字、圖形、顏色與連接線 |
| 本機儲存 | IndexedDB | 本機文件、恢復資料與待同步變更 |
| PWA | Manifest + Service Worker | 安裝、靜態資源快取、離線啟動 |
| 靜態託管 | Azure Static Web Apps Free | 提供前端檔案，不承載 WebSocket |
| 協作後端 | Node.js / TypeScript + Socket.IO，Azure App Service F1 | 房間憑證驗證、Presence、訊息轉送；僅暫存於記憶體 |

Excalidraw 元件本身不附完整協作功能。優先參考官方協作實作與 excalidraw-room，仍需整合物件合併、刪除、重連與本機儲存；不是安裝套件即可完成。

MVP 不使用 tldraw、PostgreSQL、Redis、Blob Storage、獨立 ASP.NET Core API 或付費即時服務，也不導入 WebRTC／TURN。

## 成本與容量

- 以免費配額內的服務費為零為目標，不包含開發、維運、網域或超出免費方案的額外服務費用。
- 協作測試目標為 2～4 人。F1 每個執行個體最多 5 條同時 WebSocket 連線，是全部房間合計，不是每房間 5 人；多開分頁可能增加連線。
- F1 每日 CPU 配額為 60 CPU 分鐘，不等於只能運作一小時；不支援 Always On、沒有 SLA，需接受冷啟動、重啟及配額耗盡時協作不可用。
- 容量不足時保留本機編輯與匯出，明確提示協作暫時不可用；不自動升級付費方案。
- 部署前重新核對官方配額與目標區域供應情況，詳見 [plan.md](./plan.md) 的來源與成本控制。

## 儲存與分享的限制

| 功能 | MVP 語意 |
| --- | --- |
| 自動儲存 | 儲存於目前瀏覽器的 IndexedDB，不等同雲端備份 |
| 分享連結 | 加入即時房間，不是永久文件網址 |
| 重新連線 | 先保存本機恢復副本，再向在線編輯者取得快照並合併增量；relay 不保存完整文件 |
| 所有人離開／後端重啟 | 房間狀態可能消失；持有本機副本的人須重新開房分享 |
| 換裝置 | 透過在線協作者取得資料，或匯入 JSON |
| 本機資料被清除 | 若沒有其他副本或 JSON 備份，無法保證復原 |

顯示「已存於此裝置」與「協作同步完成」兩個獨立狀態。JSON 是可編輯備份，PNG／SVG 用於分享成果，不能取代完整備份。離線首次造訪、未曾快取的畫布或資源不保證可開啟。

桌面 Chromium 的 [500／2,000 物件各 5 分鐘操作基準](docs/testing/browser-performance.md) 已建立，儲存／匯出／重載檢查通過，但觀察到超過一秒的主執行緒長任務；停頓仍待定位與改善，不能將物件上限視為流暢度保證。

目前另完成 [自動儲存序列化批次](docs/testing/canvas-save-performance.md)，減少平移／縮放時的 JSON 重複工作。CPU 取樣與固定產物交錯短測呈現部分成本下降，但縮放尾端延遲與繪製停頓仍待改善。

## 專案結構

| 路徑 | 用途 |
| --- | --- |
| apps/web/ | React 畫布、Excalidraw adapter、IndexedDB 與同步用戶端 |
| apps/relay/ | 輕量房間與訊息轉送服務 |
| packages/protocol/ | 協定型別、驗證 schema 與版本 |
| tests/ | 同步收斂、E2E、跨裝置與配額測試 |
| docs/adr/ | 技術決策與限制 |
| infra/ | 預留部署設定，目前尚未建立 |

## 快速開始與狀態

目前已有 **單人畫布與本機多人協作版本**：可建立房間、分享編輯／唯讀連結、顯示參與者與游標，並支援斷線重連及房間副本恢復。全服務最多 4 條協作連線；協作畫布最多 2,000 個文字／向量物件、10 MiB，不支援圖片或嵌入內容。

使用 Node.js 24 與 pnpm 11：

```sh
pnpm install --frozen-lockfile
pnpm dev:all
```

開啟 `http://127.0.0.1:5173`，輸入顯示名稱後建立房間，再把「編輯連結」或「唯讀連結」貼到另一個瀏覽器環境。預設只綁定本機；其他裝置無法使用此 loopback 網址。僅開發單人畫布可執行 `pnpm dev`。

截至 2026-12-02，開發基準 main 為 `74c333d`（PR #15 已合併），包含 PWA、跨瀏覽器／裝置模擬、HTTPS／WSS 實機工具、[背景返回與資料保護](docs/testing/foreground-recovery.md)、[斷線重連量測](docs/testing/reconnect-soak.md)、自動儲存與[連續縮放改善](docs/testing/canvas-render-performance.md)。文字、箭頭及圖片的[混合場景五分鐘量測](docs/testing/mixed-canvas-performance.md) 已合併；Linux relay 獨立發布包已合併；PR #16 的前端發布包與 PWA 回復測試曾合併至功能分支，本分支現從 main 補入，待本 PR 合併完成主線整合。停止後重繪尖峰、iPad 實機與雲端部署仍待驗收。完整命令及待辦見 [DEVELOPMENT.md](./DEVELOPMENT.md)、[跨瀏覽器回歸](docs/testing/cross-browser.md)、[跨裝置驗收](docs/testing/device-acceptance.md) 及 [協作操作文件](docs/collaboration.md)。

單人模式須能在協作後端未設定或不可用時獨立運作。正式託管使用 HTTPS／WSS，瀏覽器直接連至 F1，不依賴 Static Web Apps 的 API 代理。

PWA 須使用正式建置：執行 `pnpm build`、`pnpm preview`，等待「離線可用」後即可離線重開。安裝、更新前備份與儲存限制見 [PWA 操作文件](docs/pwa.md)。

實機驗收可使用 `pnpm build:devices` 與 `pnpm serve:devices` 提供 HTTPS／WSS，須先設定 LAN origin 與裝置信任的憑證；完整步驟見 [實機驗收環境](docs/testing/device-environment.md)。工具不會自動部署 Azure 或安裝 CA。

Beta relay 已提供 `pnpm start:relay` 正式啟動設定檢查、`pnpm check:relay` 健康／協定檢查及編譯產物重啟測試；建置、Linux 目標環境與回滾步驟見 [部署準備](docs/deployment.md)。實際 Azure 部署與配額驗收尚未完成。

## 授權

Flowa 自有原始碼採用 **MIT License**（SPDX：MIT）。初始化儲存庫時建立標準 LICENSE 檔案，確認著作權人與年份。

第三方套件、字型、圖示與資產維持各自授權；鎖定相依版本並保留必要聲明。技術來源與驗收細節見 [plan.md](./plan.md)。

Linux relay 發布包：`pnpm package:relay` 產生含正式依賴、授權原文與 SHA-256 的壓縮包；CI 解包驗證後保留下載產物。詳見 [發布包與授權](docs/relay-release.md)。

前端正式建置會產生可離線閱讀的第三方授權與相依清單，並檢查 8 組字型的內容雜湊；詳見 [前端授權維護](docs/frontend-licenses.md)。

前端發布：Linux 上執行 `pnpm package:web`，或以 Check 手動工作流程指定目標 HTTPS origin；產物驗證與回復步驟見 [前端發布文件](docs/web-release.md)。
