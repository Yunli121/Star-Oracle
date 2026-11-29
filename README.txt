星夜雷諾曼｜iPhone 可部署網站

包含：深藍星空風格、36 張 Q 版手繪牌卡、每日指引、洗牌／抽牌／翻牌、1/3/5/9/36 張牌陣、牌義與簡易整體解讀、牌卡圖鑑、占卜紀錄、本機 JSON 匯出／匯入、生日守護牌。

重要說明：
- 網站目前可直接部署為靜態網站，紀錄預設只存在目前裝置的瀏覽器。
- 設定頁的 Supabase 欄位目前是設定資訊入口，雲端同步尚未接上完整登入與資料同步流程；若要跨裝置同步，需額外完成 Supabase Auth/API 串接。不要把 service_role key 放在前端。
- Google Fonts 若無網路會使用系統字型。

用 iPhone 發佈到 GitHub Pages：
1. 在 Safari 開啟 https://github.com/new，建立 repository，名稱例如 lenormand-oracle，選 Public。
2. 下載並解壓縮本 ZIP。若 iPhone「檔案」App 可解壓縮，請把 ZIP 存到「檔案」後點一下解壓縮。
3. 進入新建的 GitHub repository，點 Add file → Upload files。把解壓後資料夾內的所有檔案與 cards 資料夾上傳（不要只上傳 ZIP）。
4. Commit changes。
5. 到 repository 的 Settings → Pages，在 Build and deployment 選 Deploy from a branch，Branch 選 main，資料夾選 /(root)，按 Save。
6. 等待幾分鐘，Pages 頁面會顯示網站網址：https://你的GitHub帳號.github.io/lenormand-oracle/
7. 用 iPhone Safari 開啟網址，按分享 → 加入主畫面。

若 GitHub 手機介面不好操作，可使用 Safari 的「要求桌面版網站」。上傳時必須保留 cards 資料夾結構，index.html 要位於 repository 根目錄。

跨裝置同步（進階）：
目前不是即插即用。需建立 Supabase 專案、設定 Auth、執行 supabase_schema.sql，再將前端登入與讀寫 readings 的程式碼接上。為避免誤導，本版本不會宣稱已完成雲端同步。


更新：36 張大牌陣會以桌牌網格顯示；牌背已改為海洋藍底與魚形剪影。

新版：cards/card-back.webp 為 Q 版雙髻鯊牌背。更新 script.js、style.css 與此圖片即可。36 張大牌陣為 8+8+8+8+4。
