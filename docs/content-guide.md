# 內容維護指南

## 修改位置速查

| 要修改的內容 | 位置 | 備註 |
| --- | --- | --- |
| 導覽選單與頁面文案 | `index.html` | 導覽、股票卡、文章、右側欄和頁尾都在同一檔 |
| 股票公司、狀態與百分比 | `index.html` | 目前是寫死的示意文字，不會自動更新 |
| 輪播圖片 | `index.html` | 在 `id="carousel"` 區塊更新每個 `.carousel-item` |
| 作者圖片 | `assets/images/profile.jpg` | 替換圖片時保留檔名，或同步修改 HTML 的 `src` |
| 背景、字型、動畫與自訂元件樣式 | `assets/css/style.css` | 按檔案中的區段註解尋找規則 |
| Bootstrap 本機版本 | `vendor/bootstrap/` | 僅更新 Bootstrap CSS/JS 時使用；HTML 引用路徑需保持一致 |

## 修改方式

1. 先在 `index.html` 找到對應區塊註解或可見標題，再調整內容。
2. 版面及品牌外觀放在 `assets/css/style.css`；盡量避免持續增加 inline style。
3. 新增本機圖片放入 `assets/images/`，並在 HTML 以相對路徑引用。
4. 引入新互動前先確認 Bootstrap 是否已有對應元件；目前 Bootstrap JS 已由本機 bundle 載入一次。
5. 編輯後用根目錄啟動的靜態伺服器預覽，確認相對路徑與窄螢幕排版。

## 靜態展示資料

股票摘要、新聞日期、瀏覽數、文章分類數字及作者資訊目前都只是 HTML 文字。若要展示真實資料，應新增可靠資料來源與更新流程，並清楚標示資料時間；單純改數字不會使它成為即時資訊。
