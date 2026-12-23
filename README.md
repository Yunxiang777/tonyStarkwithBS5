# Tony Stock

以股票市場為主題的單頁式前端展示網站。頁面包含六家公司的示意卡片、投資新聞文章、側欄資訊與聯絡提示框。這是靜態展示專案，沒有即時行情、後端、登入或交易功能。

**線上展示：** [Tony Stock Demo](https://yunxiang777.github.io/tonyStarkwithBS5/)

## 快速預覽

直接開啟 `index.html`，或在專案根目錄執行：

```bash
python -m http.server 8000
```

再前往 `http://localhost:8000`。

## 文件導覽

- [專案介紹](docs/overview.md)：使用者會看到的內容、功能範圍與限制。
- [架構與檔案分類](docs/architecture.md)：目錄用途、頁面區塊與資源載入關係。
- [內容維護指南](docs/content-guide.md)：修改文字、圖片、樣式與互動時的對照位置。

## 技術摘要

HTML、CSS 與原生 JavaScript 搭配本機 Bootstrap 5。沒有套件安裝或建置步驟。圖示、字型和部分新聞圖片仍由外部 CDN 提供，完整顯示需要網路連線。
