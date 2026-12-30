# SyncBoard｜互動原型與開發指南

[開啟展示首頁](https://12e96e8.github.io/SB_TEMP/) · [下載完整展示包 ZIP](https://12e96e8.github.io/SB_TEMP/downloads/SyncBoard-Demo.zip) · [多團隊白板功能規格](SyncBoard_v01/SyncBoard_v01.md)

從 [互動白板](https://12e96e8.github.io/SB_TEMP/SyncBoard_main_v01/) 開始，拖曳便條紙、選取流程節點，或到 [版型比較中心](https://12e96e8.github.io/SB_TEMP/SyncBoard_v01/team.html) 並排試用兩種團隊導覽方式。

想在本機展示時，完整解壓 ZIP，開啟最外層的 `index.html` 即可。六個畫面都能直接開啟，查詢 YouBike 即時資料時需要網路連線。

## 畫面網址

| 資料夾 | 畫面與網址 |
| --- | --- |
| `SyncBoard_main_v01` | **白板與自動化流程**<br><https://12e96e8.github.io/SB_TEMP/SyncBoard_main_v01/> |
| `SyncBoard_v01` | **多團隊工作區** · 登入、成員管理、白板與分享等 18 個畫面<br><https://12e96e8.github.io/SB_TEMP/SyncBoard_v01/> |
| `SyncBoard_v01` | **OVERDRIVE 版型比較中心** · 單一方案、雙方案並排、四方案總覽<br><https://12e96e8.github.io/SB_TEMP/SyncBoard_v01/team.html> |
| `SyncBoard_http_React_TS_v01` | **YouBike HTTP 測試器** · 查詢站點、搜尋資料、檢視 API 回應<br><https://12e96e8.github.io/SB_TEMP/SyncBoard_http_React_TS_v01/> |
| `cf` | **Cloudflare Tunnel 操作指南** · [Windows 安裝](https://12e96e8.github.io/SB_TEMP/cf/cloudflare-tunnel-updated.html#install)、[建立臨時網址](https://12e96e8.github.io/SB_TEMP/cf/cloudflare-tunnel-updated.html#quick)、[停止服務](https://12e96e8.github.io/SB_TEMP/cf/cloudflare-tunnel-updated.html#stop)<br><https://12e96e8.github.io/SB_TEMP/cf/cloudflare-tunnel-updated.html> |
| `mysql_installation` | **MySQL 安裝指南** · [安裝 Server](https://12e96e8.github.io/SB_TEMP/mysql_installation/MySQL_Installation_Guide.html#server)、[連線 Workbench](https://12e96e8.github.io/SB_TEMP/mysql_installation/MySQL_Installation_Guide.html#workbench)、[完成檢查表](https://12e96e8.github.io/SB_TEMP/mysql_installation/MySQL_Installation_Guide.html#check)<br><https://12e96e8.github.io/SB_TEMP/mysql_installation/MySQL_Installation_Guide.html> |

## 畫面預覽

| 白板與自動化流程 | 多團隊工作區 |
| :--- | :--- |
| ![白板上的便條紙、HTTP GET 節點與屬性面板](docs/previews/board.png) | ![工作區首頁的團隊卡片與白板清單](docs/previews/teams.png) |
| 選取便條紙，在右側修改內容與顏色。「執行流程」只示範節點順序，不會發送請求。 | 按「登入 SyncBoard」即可體驗。也可[直接試用邀請連結](https://12e96e8.github.io/SB_TEMP/SyncBoard_v01/?invite=SYNC-DESIGN)，按「加入團隊」切換至 UI／UX 設計小組。 |
| **四種團隊導覽版型** | **YouBike HTTP 測試器** |
| ![團隊切換式和多團隊樹狀選單並排比較](docs/previews/layouts.png) | ![HTTP 測試器的輸入、請求設定與輸出區](docs/previews/http.png) |
| 選「雙方案並排」後切換比較對象，試用團隊切換、樹狀選單、個人首頁與雙層側邊欄。 | 保留預設 GET，按「Execute step」取得 YouBike 站點資料，再切換 Table、JSON 或 Schema 檢視結果。 |
| **Cloudflare Tunnel 操作指南** | **MySQL 安裝指南** |
| ![Windows 安裝步驟與 Quick Tunnel 指令](docs/previews/tunnel.png) | ![MySQL Server 與 Workbench 下載和安裝選項](docs/previews/mysql.png) |
| 查看[執行畫面](https://12e96e8.github.io/SB_TEMP/cf/cloudflare-tunnel-updated.html#example)，找到可分享的臨時網址。 | 查看[服務啟停方式](https://12e96e8.github.io/SB_TEMP/mysql_installation/MySQL_Installation_Guide.html#service)，再依照[測試步驟](https://12e96e8.github.io/SB_TEMP/mysql_installation/MySQL_Installation_Guide.html#test)確認資料庫可用。 |

團隊原型使用瀏覽器的 `localStorage` 保存資料。登入、邀請與多人協作均為示範，資料不會同步到其他瀏覽器。

## 在本機啟動 HTTP 測試器

使用 Node.js 22，在專案根目錄執行以下指令。

```sh
cd SyncBoard_http_React_TS_v01
npm ci
npm run dev
```

開啟 <http://localhost:5173/SB_TEMP/SyncBoard_http_React_TS_v01/>。若連接埠已被占用，請使用終端機顯示的網址。查詢 YouBike 需要網路連線。

## GitHub Pages 部署

在 GitHub 的 **Settings → Pages → Source** 選擇 **GitHub Actions**。每次推送到 `main`，[部署流程](.github/workflows/deploy.yml) 會編譯 React，把 `dist/` 內的成品放到 `SyncBoard_http_React_TS_v01/`，並連同首頁、靜態原型、指南、預覽圖與展示包一起發佈。
