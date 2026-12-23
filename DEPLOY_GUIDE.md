# 2027 紐西蘭南島手冊｜上傳 GitHub Pages／Cloudflare Pages 指引

本資料夾 `web-pwa/` 已完整打包為支援 **iPhone 加入主畫面＋山區離線快取（PWA）** 的靜態網站，並且已內建 `noindex` 與 `robots.txt` 防止搜尋引擎收錄。

---

## 方案 A（推薦隱私）：Private GitHub Repo ＋ Cloudflare Pages（免費）

1. 到 GitHub 建立一個 **Private（私人）** Repository，名稱可自訂。
2. 將 `web-pwa/` 資料夾裡的 **所有檔案**（`index.html`、`manifest.json`、`sw.js`、`icon-192.png`、`icon-512.png`、`map.jpg`、`robots.txt`）放進該 Repo 根目錄並 push。
3. 登入免費的 [Cloudflare Pages](https://pages.cloudflare.com/) → 連結您的 GitHub 帳號 → 選擇這個 Private Repo → 建置設定留空直接 Deploy，幾十秒就取得專屬 HTTPS 網址（可進一步在 Cloudflare Zero Trust 設定 Email OTP 或 PIN 碼鎖定，只有家人能看）。

---

## 方案 B（最簡單免額外帳號）：免費 GitHub Pages

1. 到 GitHub 建立一個新 Repository：
   - 若為免費 GitHub 帳號，GitHub Pages 需設為 **Public**。
   - **隱私小技巧**：Repo 名稱請取一個不容易被猜到的英數字組合（例如 `my-south-trip-x9k2m7`），不要公開貼在社群平台。
2. 點選 Repo 的 **Add file → Upload files**，把 `web-pwa/` 裡面的 **7 個檔案**直接拖曳上傳並 Commit。
3. 到 Repo 的 **Settings（設定） → Pages**：
   - `Source` 選 `Deploy from a branch`
   - `Branch` 選 `main`、資料夾選 `/ (root)` → 按 **Save**。
4. 等約 1–2 分鐘重新整理頁面，上方會出現網址：`https://<您的帳號>.github.io/<Repo名稱>/`。

---

## iPhone 安裝與「山區離線測試」

1. 在 iPhone 用 **Safari**（不要用 LINE 內建瀏覽器）打開上面產生的網址，等待畫面顯示「✅ 離線快取已就緒」。
2. 點 Safari 下方 **「分享」按鈕（方框＋向上箭頭）** → 往下滑點 **「加入主畫面」** → 按「新增」。
3. 從 iPhone 桌面點開「紐西蘭南島」圖示，**開啟飛航模式再重開一次 App**，確認行程、奶蛋素英語卡與手繪地圖都能正常顯示，就大功告成！
