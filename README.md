# 收工提醒・9 小時計時器（GitHub Pages 版）

一個漂亮的單頁工具：輸入上班時間，9 小時倒數並到點提醒你收工。支援系統通知（需要 HTTPS、不可被 iframe 嵌入）。

## 一鍵部署到 GitHub Pages

1. 在 GitHub 建立一個 **公開** repository（任何名稱，例如 `offwork-timer`）。
2. 下載本專案的 zip 並解壓，把所有檔案上傳到 repo 根目錄並 Commit。
3. 到 **Settings → Pages**：
   - Source 選擇 **Deploy from a branch**。
   - Branch 選擇 **main / root**（或 `master / root`）。
4. 儲存後等數十秒，頁面會出現在：
   - `https://<你的 GitHub 帳號>.github.io/<repo 名稱>/`
5. 第一次打開頁面後，按「**啟用通知**」並允許權限。

> 提醒：GitHub Pages 本身是 HTTPS，符合瀏覽器通知的需求。若你把頁面嵌在其他網站的 iframe 裡，瀏覽器會封鎖通知。

## 自訂

- 預設倒數長度是 **9 小時**，可在 `index.html` 中搜尋 `DURATION_MS` 調整。
- 若要做成 PWA/手機捷徑，可新增 `manifest.json` 與 `service worker`。
- 需要自訂品牌/配色：修改 Tailwind 顏色 class 或加上自訂 CSS 即可。

## 開發

這是單檔案靜態頁，無需建置。直接開 `index.html` 就能使用。若要本機測試通知（需 HTTPS），可：
- 用 VS Code 擴充（如 Live Server）⚠️仍非 HTTPS，通知可能不會生效。
- 或將檔案推上 GitHub Pages/Netlify/Vercel，於 HTTPS 下測試通知。

---

Made with ❤️
