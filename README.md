# 坐標平面互動練習

> 直角坐標平面上的互動練習 Web App，支援描點模式與猜坐標模式，為國中數學課堂與自學設計。

## 📦 檔案清單

```
coordinate-plane-app/
├── index.html           # 主應用（可直接開啟使用）
├── manifest.json        # PWA 設定檔
├── sw.js                # Service Worker（離線快取）
├── icon.svg             # 主圖示（向量）
├── icon-192.png         # PWA 圖示 192×192
├── icon-512.png         # PWA 圖示 512×512
├── apple-touch-icon.png # iOS 主畫面圖示 180×180
├── favicon-32.png       # 瀏覽器分頁圖示 32×32
└── README.md            # 本檔案
```

> ⚠️ **所有檔案需一起上傳**，PWA 與離線功能才能正常運作。

## ✨ 新增功能

比起原本的單檔 HTML，這個版本新增：

- **完整 SEO meta tag** — 搜尋引擎友善、分享連結時有標題與描述
- **Open Graph / Twitter Card** — LINE、Messenger、X 分享時顯示預覽圖
- **PWA 可安裝** — 學生可加到手機/平板主畫面，像原生 App 一樣全螢幕開啟
- **離線使用** — 第一次載入後，即使教室網路斷線也能使用
- **載入動畫** — 消除 React 掛載前的白畫面
- **App 圖示** — 自動生成的主題圖示，桌面與分頁都好看

---

## 🚀 三種部署方式

三種都是免費服務，擇一即可。**GitHub Pages 最推薦**，最穩定且適合長期使用。

### 方式 A：GitHub Pages（推薦）

適合長期維護、希望有固定網址的情境。

1. 登入 [GitHub](https://github.com)，點右上角 ➕ → **New repository**
2. 輸入 repo 名稱（例如 `coordinate-plane`），設為 **Public**，按 **Create**
3. 新 repo 頁面點 **uploading an existing file**，拖入本資料夾所有檔案，按 **Commit changes**
4. 點上方 **Settings** → 左側 **Pages**
5. Source 選 **Deploy from a branch**，Branch 選 **main** / `/ (root)`，按 **Save**
6. 等 1–2 分鐘，回到 Pages 頁面會顯示網址：

   ```
   https://你的帳號.github.io/coordinate-plane/
   ```

### 方式 B：Netlify（最快）

30 秒部署完成，適合快速分享或臨時活動使用。

1. 前往 [app.netlify.com/drop](https://app.netlify.com/drop)（不需註冊也可試）
2. 將整個 `coordinate-plane-app` 資料夾**直接拖曳**到頁面中央
3. 立刻得到網址（例如 `https://random-name-123.netlify.app`）
4. 免費註冊後可自訂子域名（例如 `coord-practice.netlify.app`）

### 方式 C：Vercel

跟 Netlify 類似，如果你已有 Vercel 帳號會很方便。

1. 前往 [vercel.com/new](https://vercel.com/new)
2. 選 **Import Git Repository**（需先推到 GitHub），或用 CLI：
   ```bash
   npm i -g vercel
   cd coordinate-plane-app
   vercel
   ```

---

## 📱 學生端「安裝」到主畫面

部署完成後，給學生一個網址（或 QR Code）：

### Android / Chrome
1. 用 Chrome 開啟網址
2. 網址列右邊或選單會出現「**安裝**」或「**新增至主畫面**」
3. 點擊後，App 圖示會出現在主畫面，開啟時全螢幕無瀏覽器列

### iPhone / iPad Safari
1. 用 **Safari** 開啟網址（Chrome 不支援）
2. 點下方分享按鈕 📤 → **加入主畫面**
3. 完成後可從主畫面全螢幕開啟

### 桌機 Chrome / Edge
1. 網址列右邊會出現 ⊕ 安裝圖示
2. 點擊後 App 會變成獨立視窗，像原生程式

---

## 🔧 如何更新內容

修改任何檔案後重新上傳，**記得同時更新 `sw.js` 的快取版本號**，學生端才會拿到新版本：

```javascript
// sw.js 第 3 行
const CACHE_VERSION = 'coord-plane-v1.0.1';  // ← 改數字
```

否則離線快取會讓學生一直看到舊版。

---

## 🛠 本機測試

因為 Service Worker 需要 HTTP 協定（不能直接雙擊開啟 HTML），本機測試請用：

```bash
# Python 3
cd coordinate-plane-app
python3 -m http.server 8000

# 或 Node.js
npx serve .
```

瀏覽器開啟 `http://localhost:8000` 即可。

> 直接雙擊 `index.html` 也能看到基本功能，但 PWA 與 Service Worker 不會運作。

---

## 📝 版本資訊

- v1.0.0（2026-04）— 初版發佈，含 PWA、離線快取、社群預覽

## 📐 技術細節

- **框架**：React 18（CDN 載入，無需 build）
- **字型**：Noto Sans TC + JetBrains Mono（Google Fonts）
- **相容性**：現代瀏覽器（Chrome 90+、Safari 14+、Firefox 90+、Edge 90+）
- **無後端**：純靜態檔案，可部署到任何 CDN 或靜態主機
- **無追蹤**：不含任何分析工具或 cookie
