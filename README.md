# 高雄生活看板｜iPad mini 2 橫向一屏版（間距修正版）

本套件可部署至 GitHub Pages，主要設計目標為 iPad mini 2（iOS 12.5.8）橫向顯示。

## 本次修正

- 修正左側時間區與今日天氣區之間過大的空白。
- 左側資訊改為由上而下緊湊排列，不再使用 `justify-content: space-between` 將兩個區塊推向上下兩端。
- 時間與天氣之間改採固定小間距；較矮的可視高度另有較小間距設定。
- 保留高對比深色卡片、繁體中文、時鐘、國曆、農曆、節氣、天氣指標及月曆。
- 日出／日落時間保留在右側資訊卡，左側不再重複顯示，減少資訊重複。
- 頁面仍採單一視窗高度並關閉頁面捲動。

## 上傳 GitHub Pages

1. 解壓縮 ZIP。
2. 將 `index.html`、`README.md`、`DEPLOY_STEPS.txt` 與 `.nojekyll` 上傳至既有 Repository 根目錄。
3. 覆蓋舊版 `index.html` 並提交變更。
4. 等待 GitHub Pages 部署完成。
5. iPad Safari 重新載入網址。建議網址尾端加上 `?v=5`，例如 `https://帳號.github.io/Repository/?v=5`，以避開舊快取。
6. 使用「加入主畫面」開啟，並以橫向使用。

## 資料來源與連線

- 天氣：Open-Meteo Forecast API（高雄三民區區域代表座標，非街道級測站）。
- 農曆與節氣：lunar-javascript CDN。
- 須有網路連線才能載入天氣及日曆函式庫。

## 相容性注意

此版本以舊版 iOS Safari 可使用的 HTML/CSS/JavaScript 寫法為目標；尚未在實體 iPad mini 2 上完成驗收。iOS Safari 的工具列、主畫面模式及縮放設定可能影響實際可視高度，部署後請以該裝置的橫向畫面確認。
