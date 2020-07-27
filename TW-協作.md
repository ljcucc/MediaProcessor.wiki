歡迎和接納任何有用的 pull request！😄
## 🔧 開始協作
這裡有一些有用的資訊提供給您，幫助您 加速 開發協作。
* 🏗 [專案構造](#-專案構造) - 幫助你了解整個專案的構造
* 📝 程式撰寫風格
* 🧰 加速你開發的 API們

## 了解 MediaProcessor
什麼是 MediaProcessor？

## 🏗 專案構造

### 近期的實踐目標
* 完成所有UI都使用Javascript生成（使用DUI）

### 檔案結構
* `/public/index.html`：主要網頁實踐
* `/public/src/dui/dui.js` ：DUI 的 程式庫，裡面有很多DUI的元件建構子和模板生成器，這個待會兒會講到
* `/public/src/dui/canvas.js`：Canvas畫布主要的程式庫，在初始化的過程中會實踐DUI的物件。所以你可以在DUI的物件集中找到且使用
* `/public/src/toolbox.js`：圖層編輯區的程式實踐
* `/public/src/property.js`：這是目前暫時的程式碼，目的是為每個圖層生成不同的屬性編輯介面