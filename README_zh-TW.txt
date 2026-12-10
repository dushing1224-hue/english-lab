English Lab Mobile V2.4 Beta — 免費會員版

1. 先完成 EnglishLab_admin_only.sql 的一次性權限更新，保留所有既有會員、題目與學習進度。
2. 將本包 app.js、index.html、style.css、sw.js 四個檔案覆蓋 GitHub english-lab 儲存庫中的同名檔案。原本 words.json、manifest.webmanifest、icon-192.png、icon-512.png 等必要檔案保留不動，不需上傳電腦版詞庫、free_examples.json 或 SQL 至 GitHub。
3. Cloudflare Pages 連接原 GitHub 專案後，更新會自動部署。開啟現有 Cloudflare 網址，若仍顯示舊版，重新整理或關閉網頁再開啟；保留網站資料，不要清除瀏覽器儲存，避免遺失尚未上傳的進度。
4. 「更新題庫」只從 Supabase 免費下載管理員發布的題目；「會員」可登入／註冊及立即同步個人進度。AI、金鑰、模型、貢獻／上傳題庫介面及其 JS 請求程式已移除。原資料庫與本機學習進度儲存鍵保持不變。
5. 此更新不需要新 Cloudflare AI 來源授權，也不需重新部署 Edge Function。註冊驗證返回網址及寄信測試仍依原計畫暫緩。保留 GitHub 舊網站備用；新版本與舊版並存時，由 Supabase 權限限制舊版會員的寫入。

測試：JavaScript 與 Service Worker 語法檢查通過，DOM 引用檢查通過；沒有 AI 供應商或題庫提交 RPC 的程式。因測試環境禁止 Chromium 進入本機測試站，未完成真實瀏覽器互動／iPhone 實測。部署後請檢查啟動、更新題庫、登入及同步。若有異常，回報畫面或瀏覽器 Console 訊息。
