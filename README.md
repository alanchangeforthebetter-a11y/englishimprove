# 高中英文 Level 2 單字複習卡（1,080 字｜54 回）

依據大考中心字彙表 Level 2 製作的靜態單字複習網頁，包含 **1,080 張單字卡（編號 `#0001`–`#1080`）**，平均切分為 **54 回（每回 20 字）**。

## 檔案清單
- `index.html`：主網頁（3D 翻字卡、54 回總覽儀表板、四選一小測驗、1,080 字搜尋總表）
- `words.json`：完整 1,080 筆結構化單字資料（含 `id`、`round`、`word`、`phonetic`、`pos`、`meaning`）
- `words-data.js`：與 `words.json` 同步的腳本檔（讓本機直接雙擊 `index.html` 也能離線開啟）
- `README.md`：專案說明

## GitHub Pages 上架步驟
1. 建立一個公開的 GitHub Repository（例如 `english-level2-vocab`）。
2. 將解壓縮後的全部檔案拖曳上傳（**Add file → Upload files**）至 Repository 根目錄並 **Commit changes**。
3. 進入 **Settings → Pages**，在 **Source** 選擇 **Deploy from a branch**，Branch 選擇 **`main`**、資料夾選擇 **`/ (root)`**，按 **Save**。
4. 等待約 1～2 分鐘，開啟顯示的 `https://<你的帳號>.github.io/<Repository名稱>/` 即可使用。

## 特色功能
- **翻卡複習**：支援「英→中 / 中→英」切換、KK 音標、美式英語語音朗讀、洗牌、手機左右滑動與鍵盤快捷鍵。
- **54 回進度追蹤**：自動記錄每字「已熟記 / 待複習」狀態（瀏覽器 `localStorage`），並支援匯出／匯入 JSON 備份。
- **小測驗模式**：可針對單一回、全範圍隨機 20 題或「待複習清單」進行四選一測驗，答錯自動加入待複習。
