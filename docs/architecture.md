# 架構與檔案分類

## 目錄

```text
.
├── index.html                       # 唯一頁面：內容、版面與 Toast 初始化
├── assets/
│   ├── css/style.css                # 專案自訂樣式與動畫
│   └── images/profile.jpg           # About Me 個人圖片
├── vendor/
│   └── bootstrap/
│       ├── css/bootstrap.min.css    # 本機 Bootstrap 樣式
│       └── js/bootstrap.bundle.js   # 本機 Bootstrap 元件與互動
├── docs/
│   ├── overview.md                  # 給使用者看的專案介紹
│   ├── architecture.md              # 本文件：結構與載入關係
│   └── content-guide.md             # 維護內容與樣式的指引
└── README.md                        # 專案入口、快速預覽與文件索引
```

## 頁面區塊

```text
index.html
├── head：本機 Bootstrap、自訂 CSS、外部字型與圖示
├── navbar：品牌列、offcanvas 側邊導覽
├── stock cards：六家公司的靜態摘要
├── main column：分類按鈕、carousel、示例文章
├── aside：Latest News、Article Class、About Me、toast
└── footer：版權與社群圖示
```

## 載入與互動

- `index.html` 是網站入口，直接由瀏覽器或靜態伺服器載入。
- Bootstrap CSS 和 JS 優先使用 `vendor/bootstrap/` 內的版本；自訂樣式由 `assets/css/style.css` 載入。
- 作者圖片由 `assets/images/profile.jpg` 載入；其他部分圖片、圖示和字型仍走外部網址。
- Bootstrap bundle 負責 offcanvas、carousel 和 toast。頁尾的 inline JavaScript 只負責把 Message 按鈕接到 toast。
- 專案沒有打包器、模組匯入、路由或資料層。新增頁面功能時需自行決定是否引入這些層次。
