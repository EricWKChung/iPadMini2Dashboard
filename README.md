# 高雄生活看板（iPad mini 2 / GitHub Pages）

這是以使用者提供的 iPad 畫面作為版面參考、重新整理的人因友善版本。入口檔為 `index.html`，可直接部署到 GitHub Pages。

## 顯示功能

1. 臺灣時間：固定 GMT+8，12 小時制，顯示上午／下午及秒數。
2. 日期：繁體中文國曆年月日、星期、農曆日期及二十四節氣資訊。
3. 高雄市三民區天氣：目前溫度、體感溫度、今日最高／最低溫、今日最高降雨機率、相對濕度、風速、日出及日落。
4. 月曆：以繁體中文星期標示，醒目標示今日日期。
5. 每日背景：依臺灣日期輪替七組低干擾色系；資訊卡使用深色不透明度較高的底色，確保文字清晰。
6. 自動更新：時鐘每秒更新；天氣每 30 分鐘更新，也可手動更新；頁面重新取得焦點時會刷新。

## 人因與可讀性設計

- 重要資訊（時間、溫度、日期）使用大字與高亮色，方便遠距離辨識。
- 主要文字使用近白色，次要文字仍維持淺色；避免低對比灰字。
- 一般標籤約 15–20 CSS px，主要數值更大；按鈕最小觸控高度約 44 CSS px。
- 背景採每日變化的漸層色系，但所有資訊都放在深色資訊卡內，避免背景干擾閱讀。
- 以繁體中文標示，不使用英文作為主要資訊標題。
- 使用原生 HTML、CSS、ES5 JavaScript，不需要 Node.js、資料庫或後端伺服器。

## 上傳到 GitHub Pages

1. 解壓縮本 ZIP。
2. 在 GitHub 建立 Repository，例如 `kaohsiung-dashboard`。若使用 GitHub Free，請將 Repository 設為 Public。
3. 將 `index.html`、`README.md`、`DEPLOY_STEPS.txt` 和 `.nojekyll` 上傳到 Repository 根目錄（root），不要只上傳 ZIP。
4. 進入 Repository 的 **Settings → Pages**。
5. 在 **Build and deployment** 將 Source 設為 **Deploy from a branch**。
6. Branch 選 `main`，資料夾選 `/(root)`，按 **Save**。
7. 部署完成後，網址通常為 `https://你的GitHub帳號.github.io/kaohsiung-dashboard/`。
8. 用 iPad mini 2 的 Safari 開啟網址，點選「分享」→「加入主畫面」。

## 外部資料與網路需求

- 天氣：Open-Meteo Forecast API，無需 API Key。座標約為 22.648, 120.317，作為高雄三民區代表位置；屬於區域模式預報，不是街道級實測。
- 農曆與二十四節氣：`lunar-javascript` 1.7.7，透過 cdnjs 載入。
- 頁面需連網才能取得天氣與載入農曆函式庫。GitHub Pages 負責託管靜態網頁，無須讓家中電腦持續開機。
- 降雨機率顯示當日預報的最高降雨機率；大字溫度顯示目前模式溫度。

## iPad mini 2 使用建議

- 優先使用橫向顯示；直向也有自適應排版。
- 建議連接電源，並依使用情境調整 iPad 的自動鎖定時間。
- iOS 12.5.8 Safari 較舊，已避免使用現代前端框架及較新的 JavaScript 語法；仍建議上線後在實機測試。
- 更新版本後如仍顯示舊畫面，請在 Safari 重新載入；必要時關閉分頁再重新開啟。

## 隱私

網站為公開網頁。請勿在 Repository 放入密碼、個人資料或其他敏感資訊。本看板不要求使用者登入或輸入個人資料。
