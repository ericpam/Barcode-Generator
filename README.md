# 📊 EPD 條碼產生器 (EPD Barcode Generator)

這是一個專為客製化商品（如手機載具鑰匙圈、超商會員卡、寵物證件背面條碼等）設計的網頁版即時條碼生成工具。支援台灣財政部電子發票手機條碼（CODE 39）與超商會員條碼（CODE 128B），可即時預覽透明或純白背景效果，並自訂尺寸一鍵輸出高畫質 PNG 檔案。

## ✨ 核心功能亮點

### 1. 雙格式條碼即時生成 (Dual Barcode Formats)
* **載具條碼 (`CODE 39`)**：專為台灣電子發票手機載具條碼（如 `/ABCDEFG`）設計，確保掃碼槍精準讀取。
* **超商會員 (`CODE 128B`)**：支援高密度英數字混合編碼，適用於各大超商、賣場會員條碼與客製化編號。
* **自動空白過濾**：輸入條碼內容時自動過濾多餘空格，防止編碼錯誤或掃描失敗。

### 2. 視覺化預覽與背景切換 (Visual Preview & Background Toggle)
* **2:1 黃金比例預覽區**：內建透明棋盤格（Checkerboard）與純白（White）雙背景切換按鈕，方便確認輸出圖檔是否具備透明底色（適合雷射雕刻或 UV 直噴印刷排版）。
* **左右安全留白機制**：輸出圖檔時自動在左右兩側保留 `5%` 的安全邊距（Quiet Zone），大幅提升實體印刷後的條碼掃描成功率。

### 3. 快速尺寸預設與自訂解析度 (Presets & Custom Dimensions)
* **常用印刷尺寸一鍵套用**：
  * **`600 x 150 px`**（標準寬版比例）
  * **`500 x 120 px`**（精巧窄版比例）
* **自由調整寬高**：支援自訂任意寬度與高度（px），即時重新渲染高解析度 Canvas 畫布。

### 4. 智慧檔名優化與下載統計 (Smart Naming & Local Counter)
* **自動清理特殊符號**：下載時會自動將格式名稱與條碼內容組合，並過濾斜線等特殊字元（例如輸入 `/ABCDEFG` 選擇 CODE 39，將自動下載為 `Code39_ABCDEFG.png`）。
* **本機下載計數器**：內建 `localStorage` 計數功能，自動記錄累計生成的條碼次數。

## 📁 專案目錄結構

本專案為純前端單頁應用程式（Single-Page Application），不依賴任何外部圖片或字型檔，架構極度輕量：

```text
EPD-Barcode-Generator/
├── index.html          # 主程式（建議將 index_06.html 重新命名為 index.html）
└── README.md           # 專案說明文件
```

## 🛠️ 使用技術與外部套件

* **核心架構**：HTML5 / CSS3 / Vanilla JavaScript (ES6+)
* **條碼引擎**：[JsBarcode v3.11.5](https://github.com/lindell/JsBarcode) (透過 CDN 載入)
* **繪圖與儲存**：HTML5 Canvas API (`toDataURL`) & Web Storage API (`localStorage`)

## 🚀 GitHub Pages 部署建議

1. 將 `index_06.html` 重新命名為 **`index.html`**，並與 `README.md` 一同上傳至 GitHub Repository（例如 `EPD-Barcode-Generator`）。
2. 進入 Repository 的 **Settings** > **Pages**。
3. 在 **Build and deployment** 區塊中，將 Branch 設為 `main` 與 `/ (root)` 資料夾，點擊 **Save**。
4. 等待約 30 秒至 1 分鐘後，即可透過 `https://{您的帳號}.github.io/{倉庫名稱}/` 公開使用！

## 📄 版權聲明

© **EPD STUDIO** - 本專案介面與功能設計僅供 EPD STUDIO 客製化商品條碼生成與排版作業使用。