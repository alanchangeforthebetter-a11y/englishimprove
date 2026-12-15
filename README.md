# 高中英文 Level 2 單字複習卡（1,080 字｜54 回｜含中英例句）

依據大考中心字彙表 Level 2 製作的靜態單字複習網頁，收錄 **1,080 張單字卡（編號 `#0001`–`#1080`）**，平均切分為 **54 回（每回 20 字）**，且每張單字卡背面皆附有 **1 句實用英文例句與中文翻譯**。

## 檔案清單
- `index.html`：主網頁（3D 翻字卡＋例句朗讀、54 回進度儀表板、四選一小測驗、單字總表）
- `words.json`：完整 1,080 筆單字資料（含 `id`、`round`、`word`、`phonetic`、`pos`、`meaning`、`example`、`exampleZh`）
- `words-data.js`：與 `words.json` 同步的腳本檔（支援本機直接雙擊 `index.html` 離線開啟）
- `README.md`：專案與上架說明

## GitHub Pages 上架步驟
1. 解壓縮 ZIP 檔，取得以上 4 個檔案。
2. 在你的 GitHub Repository 點選 **Add file → Upload files**，將全部檔案上傳至根目錄並 **Commit changes**（若為更新舊版，直接覆蓋原檔案即可）。
3. 進入 **Settings → Pages**，選擇 **Deploy from a branch** → **`main`** → **`/ (root)`** → **Save**，約 1–2 分鐘即可上線使用。

## 快捷鍵
- `Space`：翻轉單字卡
- `←` / `→`：切換上一張／下一張
- `S`：朗讀英文單字
- `E`：朗讀英文例句
- `1` / `2`：標記「★ 待複習」／「✓ 已熟記」
