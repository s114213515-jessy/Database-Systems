# W12 作業：整合、測試與展示期末專題

## 作業目標

把前 11 週已完成的成果整理成一個能說明、能測試、能展示的 FastAPI + PostgreSQL Web 專案。本週**不要求大量新增功能**；優先讓既有功能穩定、設定安全，並完成一次 Demo。

## 專題範圍

以本 repository 的 Notes 與分類功能為基礎，依實際已完成的項目整合：

- 前端頁面可以載入，並能呼叫 FastAPI。
- PostgreSQL 連線與主要資料查詢正常。
- Notes CRUD、分類/標籤或 EER API（只展示已完成部分）。
- Google 登入與受保護 API（若已設定 OAuth 環境）。
- W9 查詢/預約功能、W10 錯誤處理與紀錄（依實際實作狀況展示）。
- W11 Docker 啟動與部署方式。

**未完成的功能請標示「尚未完成」或「未在此環境驗證」；不可只因教材有範例就宣稱功能已實作。**

## 作業任務

### 1. 整理專案與 README

更新 README，讓第一次看到專案的人知道：

- 專案用途與主要功能。
- 使用技術及重要資料流（Frontend → FastAPI → PostgreSQL）。
- 本機啟動與 Docker 啟動方式。
- `.env.example` 各欄位用途；不要提供真實密碼。
- 主要 API 路徑及如何開啟 `/api/docs`。
- 哪些功能已完成、哪些尚未完成或需要外部設定。

### 2. 驗證主要操作流程

選擇適用的 User Flow，逐步操作並記錄結果：

```text
開啟首頁
→ 確認頁面資料載入
→ 登入（若已設定）
→ 查詢資料
→ 新增或更新一筆測試資料
→ 確認資料庫/API 回傳更新結果
→ 登出（若已設定）
```

使用虛構資料；不要使用真實學生個資、密碼、Cookie 或 Token。

### 3. 執行自動化測試

在專案根目錄執行目前 repository 提供的測試：

```powershell
python -m unittest discover -s tests -v
```

報告需記錄實際通過/失敗數與失敗原因。若新增 API 測試，至少涵蓋 3 種重要情境，例如：

- health check 成功。
- 不存在的資源回傳 404。
- 未登入呼叫受保護 API 回傳 401。
- 無權限操作回傳 403。
- 輸入格式錯誤回傳 422。

測試不得連到 production database，也不得把測試資料寫進正式環境。

### 4. 執行部署 Smoke Test

依你實際可用的環境選擇：

- **本機 Docker：** 測首頁、`/api/health`、`/api/docs` 和一個資料庫 API。
- **Ubuntu VM 或課程測試站：** 從另一台可連線的裝置測試部署網址。
- **尚無可部署環境：** 完成 Docker 本機測試，並說明缺少的網域、HTTPS、主機或 OAuth 設定；不可假造公開網址。

Smoke Test 至少記錄：

- 服務網址或本機位址。
- 執行日期和測試端點。
- HTTP status 與重要回應結果。
- 若失敗，記錄錯誤與下一步處理方式。

HTTP 200 只代表伺服器有回應，還要實際操作頁面主要按鈕並檢查瀏覽器 Console、Network。

### 5. 公開或展示前安全檢查

逐項確認並在報告標示「通過／未通過／不適用」：

- `.env`、`.env.docker`、密碼、JWT/Session secret、OAuth client secret 沒有提交到 Git。
- `.env.example` 只有假資料或空值。
- API 沒有使用 PostgreSQL `postgres` 管理者帳號連線。
- Notes、會員及其他非公開資料 API 有符合預期的 Authentication/Authorization。
- 正式部署使用 HTTPS；Cookie Secure 設定符合部署協定。
- CORS 只允許必要來源，不任意允許 `*` 搭配 credentials。
- PostgreSQL 不直接暴露到公網；只開放必要來源。
- 錯誤回應不洩漏 traceback、SQL、檔案路徑或 secret。
- Log 不包含密碼、JWT、Cookie、Authorization Header 或完整個資。
- 使用的資料均為虛構資料。

若某項未完成，說明目前風險和未公開部署的安排；不要為了打勾而開放不必要的 port 或權限。

### 6. 準備 3–5 分鐘 Demo

建議展示順序：

1. 說明系統解決什麼問題及架構。
2. 開啟網站與 `/api/docs`。
3. 示範一條成功的資料操作流程。
4. 示範一個錯誤情境，說明 API 如何回應。
5. 說明測試結果、部署方式及一項安全措施。
6. 誠實說明目前限制或尚未完成的功能。

Demo 不能出現真實帳號密碼、Token、Cookie、個資或資料庫連線字串。

## 繳交內容

- 更新後的 `README.md`。
- `W12_REPORT.md`，依下方格式記錄測試和安全檢查。
- 至少 3 張不含秘密或個資的畫面：首頁、API/測試結果、Docker 或部署狀態。
- Demo 投影片或簡短展示大綱（可用 `W12_REPORT.md` 的 Demo 段落代替）。
- 所有程式和文件變更以有意義的 Git commit 提交。

### W12_REPORT.md 格式

```text
# W12 期末專題紀錄

## 專案簡介
- 專案用途：
- 已完成的功能：
- 尚未完成／未驗證的功能：

## 測試結果
- 執行的測試命令：
- 通過/失敗數：
- 主要 User Flow：
- Smoke Test 位址與結果（不可包含秘密）：

## 安全檢查
- Secrets 未提交：
- Authentication / Authorization：
- HTTPS / CORS / DB 網路設定：
- Log 與錯誤訊息：
- 虛構資料確認：

## Demo 流程
1.
2.
3.

## 反思
- 最花時間的部分是什麼？你怎麼確認問題在哪裡？
- 哪一個測試最能證明系統真的正常？
- 如果再多一週，你會優先改善什麼？為什麼？
```

## 驗收標準（100 分）

| 項目 | 配分 |
|---|---:|
| README 清楚、可依步驟啟動專案 | 15 |
| 主要 User Flow 可操作，前端/API/DB 串接清楚 | 25 |
| 自動化測試有執行並如實記錄結果 | 20 |
| 部署 Smoke Test 或本機 Docker 測試有證據 | 15 |
| Secrets、權限、HTTPS/CORS、錯誤與 Log 安全檢查 | 15 |
| Demo 表達清楚，反思和未完成事項誠實 | 10 |

## 提交前 Checklist

- [ ] 從 README 的步驟可以啟動專案。
- [ ] 自動化測試已執行，報告記錄真實結果。
- [ ] 至少完成一條端到端 User Flow。
- [ ] 部署或 Docker Smoke Test 有結果；無法部署時已說明原因。
- [ ] 沒有把 `.env`、憑證、Token、Cookie 或真實個資提交。
- [ ] 未完成的功能沒有被描述成已完成。
- [ ] Demo 使用虛構資料，畫面中沒有敏感資訊。
