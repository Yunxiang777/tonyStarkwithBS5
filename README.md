# Tony Stock

Tony Stock 是一個以股票市場為主題的單頁式前端展示網站。使用者可以瀏覽股票卡片、投資新聞、文章分類與作者介紹；頁面以深色背景、品牌圖示和動態效果呈現金融資訊入口的視覺概念。

> 這是靜態展示／練習專案。股票名稱、漲跌幅、新聞、分類數字與個人資料都是寫在 HTML 裡的示意內容，並未連接即時行情、新聞服務、資料庫或登入系統，也不提供真實交易功能。

**線上展示：** [Tony Stock Demo](https://yunxiang777.github.io/tonyStarkwithBS5/)

## 使用者會看到什麼

- **頂部導覽**：Tony Stock 品牌列與側邊選單，列出 Markets、Stocks、Funds、ETFs 等導覽項目。
- **股票摘要卡**：Tesla、Microsoft、Apple、Intel、Nvidia、Google 六家公司及固定的示意漲跌幅與市場標籤。
- **市場內容區**：Markets、Stocks、Funds、ETFs 分類按鈕、三張圖片輪播，以及一篇關於美國債務上限與市場波動的示例文章。
- **右側資訊欄**：Latest News、Article Class、About Me 個人介紹，以及可點擊開啟的 Message 提示框。
- **頁尾**：版權文字與社群平台圖示。

## 專案架構

```text
.
├── index.html                 # 單頁內容、版面結構與少量 Toast 互動程式
├── style.css                  # 自訂背景、動畫、字型與元件樣式
├── bigshow.jpg                # About Me 區塊的個人圖片
├── bootstrap/
│   ├── css/bootstrap.min.css  # 本機 Bootstrap 樣式
│   └── js/bootstrap.bundle.js # 本機 Bootstrap 元件互動
└── README.md                  # 專案簡介與使用說明
```

### 頁面組成

```text
index.html
├── Head：Bootstrap、圖示、字型與 style.css
├── Navbar：品牌列與 offcanvas 側邊導覽
├── 股票卡片：六家公司的靜態摘要
├── 主要內容欄：分類按鈕、圖片輪播、示例文章
├── 側欄：最新消息、文章分類、作者資訊、Toast
└── Footer：版權文字與社群圖示
```

## 技術與互動

- **HTML** 負責所有頁面內容與結構；沒有 JavaScript 框架或前端建置工具。
- **Bootstrap 5** 提供網格排版、卡片、offcanvas 導覽、carousel 與 toast。專案內附 CSS 和 JS，無須安裝套件即可使用。
- **style.css** 定義品牌樣式、漸層框線動畫、背景動畫及互動外觀。
- 頁面自訂 JavaScript 用於開啟 Message toast；導覽列與輪播使用 Bootstrap 元件互動。
- Font Awesome、Bootstrap Icons、Google Fonts，以及部分新聞圖片從外部 CDN 載入，因此需連網才能完整呈現相關素材。

## 如何預覽

直接用瀏覽器開啟 `index.html` 即可查看。若要在本機啟動簡易靜態伺服器，可在專案目錄執行：

```bash
python -m http.server 8000
```

接著瀏覽 `http://localhost:8000`。

## 已知範圍

- 股票價格／百分比、新聞文字與日期都是固定展示資料，不會更新。
- 導覽分類按鈕與多數 `#` 連結目前是視覺元素，沒有連到對應頁面或篩選內容。
- 沒有後端 API、資料儲存、使用者帳號或交易流程。
