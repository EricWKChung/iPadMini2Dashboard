# 高雄生活資訊看板（iPad mini 2 / iOS 12.5.8）

此專案依照已確認的視覺預覽製作，目標顯示環境為 iPad mini 2 橫向 1024 × 768。建議透過 Safari「加入主畫面」方式使用。

## 功能

- 台灣時間：固定 UTC+8、12 小時制，繁體中文日期與星期。
- 農曆日期、二十四節氣；月曆每格顯示國曆及農曆／節氣。
- 高雄市三民區天氣：座標 22.646, 120.312，Open-Meteo，`forecast_days=2`，`timezone=Asia/Taipei`。
- 顯示目前溫度、體感溫度、今日最高／最低溫、今日降雨機率、濕度、風速、日出日落及明日天氣。
- 生活建議依氣溫、體感溫度及降雨機率動態調整。
- AQI 使用固定離線參考值 35（良好），明確不是即時測站資料，不呼叫外部空品 API。
- 紫外線優先採 Open-Meteo 的每日 UV 預報；無法取得時使用內建離線參考值。
- 7 組深色主題，每天以台灣時間 05:00 為切換點自動輪替。
- 每日日期種子線上風景桌布；逾時或載入失敗會顯示內建 SVG 山海插畫。
- 右下角可手動切換「主題 1/7」及「換張桌布」。
- 直向時顯示全螢幕旋轉提醒；橫向版面固定為單頁，禁止上下捲動。

## GitHub Pages 部署

1. 建立 GitHub Repository（建議設為 Public）。
2. 將本資料夾內的 `index.html`、`README.md`、`DEPLOY_STEPS.txt`、`.nojekyll` 上傳至 Repository 根目錄。
3. 開啟 Repository 的 **Settings → Pages**。
4. Source 選擇 **Deploy from a branch**。
5. Branch 選擇 **main**，資料夾選擇 **/(root)**，按 Save。
6. 部署完成後，以 iPad Safari 開啟 GitHub Pages 網址。
7. 在 Safari 選擇「分享 → 加入主畫面」，之後由主畫面圖示開啟。

## 外部資料與離線備援

- 天氣：Open-Meteo Forecast API，不需 API Key。天氣 API 失敗時使用內建預設數值，狀態顯示「離線預設資料」。
- 農曆／節氣：`lunar-javascript` 1.8.3，先由 jsDelivr 載入，失敗時改由 unpkg 載入。此資料庫需網路連線；若兩個 CDN 都無法連線，頁面仍可顯示時鐘、離線天氣、月曆國曆日期及 SVG 桌布，但農曆／節氣會顯示連線提示。
- 桌布：Lorem Picsum。若無法載入或逾時，退回頁面內建 SVG 風景插畫。
- AQI 35 是內建離線參考值，不代表三民區即時測量結果；此頁不呼叫空品 API。

## iOS 12.5.8 相容性與顯示

- 主程式使用 ES5 語法（`var`、一般 `function`），不使用 `let`、`const`、箭頭函式、可選鏈或模板字串。
- 主要雙欄結構使用 HTML table 與 `table-layout: fixed`；不使用 CSS Grid 或 Flexbox。
- 設定 `100vh`、固定定位及 `overflow: hidden`。已在 Chromium 以 1024 × 768 視窗模擬，確認文件高度不超過視窗且沒有上下捲動；此模擬不能取代實體 iPad 驗收。
- iOS Safari 的網址列／工具列可能影響瀏覽器模式的可視高度，因此建議加入主畫面後使用。
- 網頁無法強制作業系統鎖定方向；直向時會顯示旋轉提示。
- 建議 iPad 時區設為「台北」、啟用自動日期與時間並接上電源。

## 更新頻率

- 時鐘：每秒更新。
- 天氣：每 30 分鐘更新；重新切回頁面時也會更新。
