歡迎和接納任何有用的 pull request！😄
## 🔧 開始協作
這裡有一些有用的資訊提供給您，幫助您 加速 開發協作。
* 🏗 [專案構造](#-專案構造) - 幫助你了解整個專案的構造
* 📝 程式撰寫風格
* 🧰 加速你開發的 API們

## 了解 MediaProcessor
什麼是 MediaProcessor？Media Processor 是一個極簡主義風格的一個圖像媒體編輯器 。 
![](https://user-images.githubusercontent.com/22980191/88569421-fdb89800-d06c-11ea-9c12-2cc048694304.png)
任何編輯都基於 “圖層”，在你更動相片之前，原始檔案不會被破壞。就好像紙上談兵，你可以嘗試很多不同會更改到檔案本質的動作，例如翻轉圖片、縮放圖片等等……這些動作都在傳統的繪圖軟體，例如 Photoshop，圖片的物件都會被更改到。

Photoshop:
```
* Image
   ↓ (Change)
* Croped Image (You can't change this after action)
```
MediaProcessor:
```
1. 
* Image layer
* Filter-1 layer 
* Crop layer
* Filter-2 layer 
   ↓ (Change)
* Result image

2. Crop layer removed
* Image layer
* Filter-1 layer 
* Filter-2 layer 
   ↓ (Change)
* Result image
```

但是如果你使用MediaProcessor來編輯，裁切是一個圖層，圖層接受上方的資源接著把結果傳授自下方，如果把裁切移除，結果就是圖片沒有被裁切。藉由這個操作可以讓使用者在編輯圖片的同時不會影響到整體專案的進行。


## 🏗 專案構造

### 近期的實踐目標
* 完成所有UI都使用Javascript生成（使用DUI）

### 檔案結構
* `/public/index.html`：主要網頁實踐
* `/public/src/dui/dui.js` ：DUI 的 程式庫，裡面有很多DUI的元件建構子和模板生成器，這個待會兒會講到
* `/public/src/dui/canvas.js`：Canvas畫布主要的程式庫，在初始化的過程中會實踐DUI的物件。所以你可以在DUI的物件集中找到且使用
* `/public/src/toolbox.js`：圖層編輯區的程式實踐
* `/public/src/property.js`：這是目前暫時的程式碼，目的是為每個圖層生成不同的屬性編輯介面