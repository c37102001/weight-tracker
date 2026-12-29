# 體重與運動紀錄

以每日體重登記和長期趨勢為主的繁體中文靜態網站。首頁提供快速登記、體重與運動統計，月曆整合每天的兩類紀錄，歷史頁可依日期篩選、編輯與刪除。頂部可直接切換 Charlie 和 Angela。每台裝置以 localStorage 記住上次選取的人，紀錄存於 Cloud Firestore。

## 專案架構

| 檔案 | 用途 |
| --- | --- |
| `index.html`、`styles.css` | 網頁版型、響應式樣式與對話視窗 |
| `js/app.mjs`、`js/ui.mjs` | 頁面、互動、日曆與數值顯示 |
| `js/chart.mjs`、`js/model.mjs` | 折線圖、台灣日期、篩選與統計 |
| `js/store.mjs` | Firebase Web SDK、即時訂閱與交易 |
| `firebase-config.js` | Firebase Web 應用程式設定範例 |
| `users-config.js` | 兩位使用者的顯示名稱 |
| `firestore.rules`、`firebase.json` | Firestore 規則與模擬器設定 |

網站使用原生 HTML、CSS、JavaScript 和 Firebase Web SDK CDN。正式網站可直接在 GitHub Pages 提供靜態檔案，瀏覽器直接連線至 Firestore。

## 建立及設定 Firebase

1. 在 [Firebase 主控台](https://console.firebase.google.com/) 建立專案，依用量選擇 Spark 免費方案。
2. 在 **建構 → Firestore Database** 建立預設的 Cloud Firestore 資料庫，選擇 Standard 版及適合的區域。建立時可選擇正式模式。
3. 在 **專案設定 → 你的應用程式** 註冊 Web 應用程式。將主控台提供的 `firebaseConfig` 物件填入 `firebase-config.js`，保留 `export const firebaseConfig = …`。只需 Firebase 提供的公開 Web 設定。
4. 在 **Firestore Database → 規則** 貼上 `firestore.rules` 並按「發布」。也可使用 Firebase CLI 指定專案發布。

```sh
npx firebase-tools login
npx firebase-tools deploy --only firestore:rules --project YOUR_PROJECT_ID
```

[Firebase Web 設定](https://firebase.google.com/docs/web/setup) · [Firestore 規則部署](https://firebase.google.com/docs/firestore/security/get-started)

## 資料結構與公開存取

| 集合 | 文件 ID | 欄位 |
| --- | --- | --- |
| `weightRecords` | `使用者ID_YYYY-MM-DD`，例如 `charlie_2026-12-29` | `id`、`userId`、`date`、`weight`、`note`、`createdAt`、`updatedAt` |
| `exerciseRecords` | Firestore 自動產生 ID | `id`、`userId`、`date`、`type`、`durationMinutes`、`calories`、`createdAt`、`updatedAt` |

`userId` 固定使用 `charlie` 或 `angela`，在 `users-config.js` 編輯 `name` 即可更改顯示名稱。紀錄日期以 `YYYY-MM-DD` 儲存，依台灣時區決定今天與統計界線，每週從週一開始。時間戳由 Firestore 產生。運動類型為 `cardio` 或 `strength`，空白熱量存為 `null`，填入的零存為數字 `0`。每人每天一筆體重，運動可登記多場。移動平均與統計由原始紀錄即時計算。

Firestore 規則公開允許讀取、符合規則的寫入與刪除。兩位使用者的切換是紀錄篩選，沒有登入或身分驗證。可存取 Firestore 的人可以讀寫兩位使用者的資料。固定密碼 `0913` 只用於網站介面的防誤刪，能從前端程式碼查看，也能直接透過 Firestore API 繞過。

## 本機啟動與測試

在專案目錄啟動靜態伺服器。

```sh
python3 -m http.server 8000 --bind 127.0.0.1
```

開啟 `http://127.0.0.1:8000/`。正式 Firebase 設定已填寫時，這個網址會操作同一個正式資料庫。

要使用獨立測試資料，另開終端機啟動 Firestore Emulator。請安裝 Firebase CLI 所需的 Node.js 與模擬器所需的 Java。

```sh
npx firebase-tools emulators:start --only firestore --project demo-weight-tracker
```

開啟 `http://127.0.0.1:8000/?emulator=1`。測試參數只在本機主機名稱生效，模擬器沿用同一份規則。可用一般視窗和無痕視窗各開一次，驗證兩個獨立瀏覽器在選取同一人時同步收到更新。切換使用者後，可在同一天各自登記一筆體重，並確認編輯或刪除只影響所選的人。

```sh
node --test tests/model.test.mjs
```

[Firestore Emulator 使用說明](https://firebase.google.com/docs/emulator-suite/connect_firestore)

## GitHub Pages 部署與更新

1. 建立 GitHub 儲存庫，將專案檔案提交到 `main` 並推送至該儲存庫。先確認已填寫 Firebase Web 設定並發布 Firestore 規則。
2. 在 GitHub 儲存庫的 **Settings → Pages**，將 **Source** 選為 **Deploy from a branch**，選取 `main` 和 `/(root)` 後儲存。
3. 部署完成後，在 Pages 設定開啟網站網址。專案網站通常位於 `https://OWNER.github.io/REPOSITORY/`。網站使用相對資源路徑與網址片段導覽，可在儲存庫子路徑執行。
4. 日後提交更新並推送至同一分支，GitHub Pages 會重新部署。若更新 Firestore 規則，也要在 Firebase 另行發布。

[GitHub Pages 發布設定](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site)
