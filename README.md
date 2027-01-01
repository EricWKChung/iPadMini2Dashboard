# 高雄生活看板－iPad mini 2 橫向一屏版（第四版天氣上移修正版）

本套件以第四版「高雄生活看板－iPad mini 2 一屏版」為基礎，只針對左側今日天氣區塊的位置做修正。

## 本次修正
- 今日天氣整個區塊上移 64 CSS px，讓降雨機率、相對濕度、風速等指標完整落在面板可視範圍內。
- 將天氣區塊設為不可收縮，避免舊版 Safari 在可視高度不足時壓縮區塊內容。
- 保留第四版的原有配色、時間、農曆、節氣、氣象、月曆、背景輪替及橫向一屏配置。
- 未套用第五版的其他間距修改。

## 功能
- 台灣時間（GMT+8、12 小時制、秒數）
- 國曆日期、星期、農曆、二十四節氣
- 高雄市三民區天氣：目前溫度、體感溫度、今日高低溫、降雨機率、濕度、風速、日出日落
- 月曆及今日標示
- 每日七種背景色系輪替
- 橫向單頁配置，頁面及卡片不提供垂直捲動

## 上傳 GitHub Pages
1. 解壓縮 ZIP。
2. 將 `index.html`、`README.md`、`DEPLOY_STEPS.txt`、`.nojekyll` 上傳到 GitHub Repository 根目錄並覆蓋舊檔。
3. GitHub Repository → Settings → Pages。
4. Source 選擇 `Deploy from a branch`，Branch 選 `main`，資料夾選 `/(root)`。
5. 等待 GitHub Pages 部署完成，再用 iPad Safari 開啟網址。
6. 可在網址後加上 `?v=4-weather-up` 以避開舊快取；建議 Safari「加入主畫面」後橫向開啟。

## 相容性與資料說明
- 使用原生 HTML/CSS/JavaScript，未使用 React 等前端框架。
- 農曆/節氣由 CDN 載入 `lunar-javascript`。
- 天氣由 Open-Meteo API 提供，座標為高雄三民區代表位置（區域預報，不是街道級測站）。
- 農曆及天氣資料需要網路連線。
- 本次針對天氣區塊上移進行 CSS 修正及瀏覽器尺寸模擬；仍建議在實體 iPad mini 2 上確認 Safari 顯示效果。
