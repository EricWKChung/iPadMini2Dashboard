# 高雄生活看板（iPad mini 2 橫向一屏版）

本套件以 iPad mini 2 橫向顯示為目標，重新採用固定視窗上下左右定位，避免舊版 iOS Safari 對 `100vh` 的高度計算差異造成頁面超出螢幕。

## 功能
- 台灣時間（GMT+8、12 小時制、秒數）
- 國曆日期、星期、農曆、二十四節氣
- 高雄市三民區天氣：目前溫度、體感溫度、今日高低溫、降雨機率、濕度、風速、日出日落
- 月曆及今日標示
- 每日七種背景色系輪替
- 橫向單頁配置，頁面及卡片不提供垂直捲動

## 上傳 GitHub Pages
1. 解壓縮 ZIP。
2. 將 `index.html`、`README.md`、`DEPLOY_STEPS.txt`、`.nojekyll` 上傳到 GitHub Repository 根目錄。
3. GitHub Repository → Settings → Pages。
4. Source 選擇 `Deploy from a branch`，Branch 選 `main`，資料夾選 `/(root)`，按 Save。
5. 等待 GitHub Pages 部署完成，再用 iPad Safari 開啟網址。
6. Safari 分享 → 加入主畫面。若從 Safari 分頁使用，請先收合工具列或加入主畫面，以取得較大的顯示空間。

## iPad 設定
- 建議橫向使用，螢幕方向鎖定為橫向。
- 建議加入主畫面後啟動，顯示區域較完整。
- iPad 保持網路連線，才能載入農曆函式庫及天氣預報。
- 可將自動鎖定調整為適合看板使用的時間，並接上電源。

## 相容性與資料說明
- 使用原生 HTML/CSS/JavaScript，未使用 React 等前端框架。
- 農曆/節氣由 CDN 載入 `lunar-javascript`。
- 天氣由 Open-Meteo API 提供，座標為高雄三民區代表位置（區域預報，不是街道級測站）。
- 需要網路連線；若 CDN 或天氣服務暫時無法連線，對應欄位會顯示資料暫缺/錯誤訊息。

## 顯示尺寸
iPad mini 2 的橫向邏輯解析度通常約為 1024 × 768 CSS px（實際可視高度會因 Safari 工具列或加入主畫面模式而變動）。本版以橫向固定視窗及較緊湊雙欄版面配置，並針對較矮的可視高度提供額外壓縮規則。不同瀏覽方式仍可能略有差異，請優先使用「加入主畫面」模式。
