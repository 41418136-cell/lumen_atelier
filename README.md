# 拾光書廊 LUMEN ATELIER

以精品書店為主題的靜態單頁展示網站（單一 `index.html`，零建置即可部署於 GitHub Pages）。全站預設為輕量 2D 平面書架，並可切換至內顯友善的 3D 階梯式木質展示台與單書 360° 預覽。

## 主要功能

- **2D / 3D 雙視圖切換**：預設以 2D 平面書架載入（零 WebGL 負擔）；切換至 3D 模式後，以真實書店 75° 傾角的「上 2 下 3」木紋階梯展示台陳列五冊選書。
- **單書 360° 互動預覽**：點擊任一書籍即可旋轉檢視封面、直排書背、封底與環繞式書腰，並瀏覽出版規格與模擬讀者筆記。
- **內顯友善與自動休眠**：3D 採用低載 `MeshLambertMaterial`、按需渲染（靜止即停繪），並在切換分頁、視窗失焦或開啟抽屜時自動暫停 3D 運算。
- **開發人員選項與書架後台**：支援即時修改五冊書名、作者、定價、配色、排版風格、書腰文案與實體毫米尺寸，變更同步重繪至 2D／3D 並保存於 `localStorage`。
- **獨立 UI 技術文件空間**：點擊「UI 技術文件」可開啟獨立抽屜檢視技術規格，並透過頁內超連結直接傳送、高亮標示網站中對應的實作位置。

## 使用技術

- **架構**：單檔靜態 HTML5 / Vanilla JavaScript（無需打包工具）
- **樣式與字型**：Tailwind CSS (CDN)、Google Fonts（Noto Serif TC / Noto Sans TC / Cormorant Garamond / JetBrains Mono）
- **3D 與紋理**：Three.js r128、HTML5 2D Canvas 程式化封面與木紋生成
- **資料保存**：Browser `localStorage`

## 部署至 GitHub Pages

1. 將 `index.html` 與本 `README.md` 上傳至你的 GitHub Repository 根目錄。
2. 前往 Repository 的 **Settings → Pages**。
3. 在 **Build and deployment → Branch** 選擇 `main`（根目錄 `/root`）並按下 **Save**，稍候即可透過 GitHub Pages 網址瀏覽。

## 資產與免責聲明

本網站為網頁 UI 設計與開發模擬展示專案。站內書目採「公有領域經典原著＋原創虛擬選書」配置，所有封面與木紋皆由程式即時繪製（無外部侵權抓圖），字型採用 Google Fonts 開源字型（SIL OFL）；所有交易與藏書袋流程皆為前端模擬，不提供實際商業販售。
