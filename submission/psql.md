https://github.com/s114213515-jessy/Database-Systems

# psql.md：FastAPI + PostgreSQL 後端系統開發 學習紀錄

> 依老師課綱 W01–W12 的順序，每週寫：我做了什麼、驗收標準完成狀況、心得。
> 學習脈絡與 AI 使用方式另見 [ai.md](ai.md)；所有 SQL 在 [`psql/`](psql/)。
> 驗收狀態依 GitHub 上的程式與 2026-12 實測判斷：[x] 完成、[ ] 未完成或待確認。


## W01：FastAPI 專案架構與基礎 API

**我做了什麼**：建立 venv 與 `app/` 專案結構、`/api/health`、`/api/version`、`POST /api/items`（Pydantic `Item`），`.gitignore`、`.env.example`，push 到 GitHub（commit 09-21）。

**驗收**
- [x] `/docs` 能開啟並看到自訂端點
- [x] `POST /api/items` 傳錯型別（price 填 `"abc"`）回 422
- [x] 根目錄 `.gitignore`，`.env` 不進版控
- [x] `.env.example` 已 commit 並出現在 GitHub

**心得**：一開始建立 FastAPI 專案時，我才發現寫出 API 程式只是第一步，還要先把資料夾整理好、建立虛擬環境，並確認套件安裝在正確的位置。完成 `/health` 後，我可以用瀏覽器確認服務有沒有正常啟動，也能在 `/docs` 直接看到 API 說明，覺得比自己從頭寫文件方便很多。練習 Git 時，我也學到本機和 GitHub 如果一開始各自有不同檔案，合併時就要多處理一次；所以先想好 repository 要怎麼建立，後面的 push 會比較順。安裝 Git 後，VS Code 也不一定會立刻讀到新的 PATH，重新開啟程式才能載入更新後的環境設定。這週讓我知道，專案骨架、工具設定和版本管理雖然不像 API 功能那麼明顯，卻會影響後面每一步能不能順利進行。

## W02：PostgreSQL 安裝與連線

**我做了什麼**：安裝 PostgreSQL 18，用 `psql/createdb.sql` 建 `fastapi_dev`、`dev_user`、`notes`；`app/core/db_test.py` 連線成功；`notes` 加入 API（commit 09-22）。

**驗收**
- [x] Python 程式能連上 PostgreSQL（`連線成功: fastapi_dev`）
- [x] 能說明密碼為何放 `.env`：不寫死在程式、不上傳 GitHub，換環境只改設定
- [x] 會用 Swagger `/docs` 測 API 與資料格式

**心得**：安裝 PostgreSQL 並讓 Python 成功連線後，我才比較清楚 API 和資料庫是兩個不同的部分：API 負責接收請求，資料庫負責保存資料，中間還需要正確的連線設定。用 `psql` 查詢和新增資料，讓我能直接確認資料到底有沒有寫進資料庫；VS Code 的 SQLTools 擴充功能也讓我不用一直切換工具就能查看資料。另一個重要觀念是不要什麼事情都用 `postgres` 管理者帳號做，開發時可以建立自己的資料庫帳號，只給它需要的權限。資料庫連線字串則放在 `.env`，避免把密碼直接寫進程式或上傳到 GitHub。這週我也開始理解把路由、資料存取和資料格式分開的好處：程式各自負責一件事，之後要修改時比較容易找到位置。

## W03：Run FastAPI as Web App and API

**我做了什麼**：`run.bat` 啟動在 7777 port；FastAPI 同時提供首頁與 `/api/*`；靜態檔案只開放白名單（commit 09-22、09-28）。

**驗收**
- [x] local IP 可存取
- [ ] 學校 `https://demo.wke.csie.ncnu.edu.tw/<學號>` 可存取
- [x] 測試並記錄問題：瀏覽器快取 → 無痕視窗或 F12 Network 勾 Disable cache

**心得**：這週把 FastAPI 同時當成網站和 API 的伺服器，讓我看到同一個服務可以依照不同網址提供不同內容：首頁可以回傳網頁，API 路徑則負責資料請求。把 API 統一放在 `/api/` 底下，路徑比較容易辨認，也比較不會和網站頁面混在一起。靜態檔案也不能不加限制地全部公開，所以需要只提供網頁真正會用到的檔案。測試時我注意到瀏覽器可能會保留舊的快取，讓畫面看起來像程式沒有更新；用無痕視窗或開發者工具停用快取，可以幫助我分辨是程式本身有問題，還是瀏覽器仍在使用舊檔案。這讓我學到，測試網站時不能只看畫面，也要留意瀏覽器和伺服器之間實際傳送了什麼。

## W04：CRUD API 完整實作

**我做了什麼**：Notes 的 `POST/GET/GET {id}/PUT/DELETE`，分成 routers（`app/api`）→ schemas → repositories → core（commit 09-29）。

**驗收**
- [x] 五個 CRUD 端點正常運作
- [x] 找不到資源回 404

**心得**：完成 Notes 的 CRUD 後，我對 API 的操作方式比較有概念了：`POST` 用來新增、`GET` 用來查詢、`PUT` 用來更新、`DELETE` 用來刪除。比起只看程式碼，我用 `/docs` 實際送出請求後，更容易看懂資料如何從 API 傳到資料庫，再回到畫面。錯誤情況也很重要，例如查詢或刪除不存在的筆記時，回傳 `404` 才能讓使用 API 的人知道資料沒有找到，而不是誤以為操作成功。程式分成 Router、Schema、Repository 和資料庫連線幾個部分後，雖然檔案變多了，但每一層的工作比較清楚，修改 API 格式或資料庫查詢時也比較不容易全部混在一起。教材中的 SQLAlchemy 範例讓我認識 ORM 的概念；實際專案目前使用 Psycopg 和 Repository 函式，兩種寫法需要分清楚，不能直接把範例當成現有程式碼照抄。

## W05：關聯式設計：View

**我做了什麼**：
- `psql/w05_relations.sql`：`categories`（一對多，`ON DELETE SET NULL`）、`tags` 與 `note_tags`（多對多，複合主鍵）。
- `psql/academic.sql`：`class`、`inheritance`、`object`、`co`，function `insertclass()`，view `vd_subclass`，API 帳號只給 view `SELECT` 與 function `EXECUTE`（commit 10-06、10-13）。

**驗收**
- [x] 多資料表關聯查詢
- [x] 用 function 在單一交易內新增資料
- [x] 用 view 對應 API 需求

**心得（關聯）**：把分類和標籤加進 Notes API 時，我才發現一對多和多對多不只是關係圖上的名稱不同，也會影響資料表怎麼設計。分類和筆記是一對多，所以把 `category_id` 放在 `notes`；筆記和標籤是多對多，則需要 `note_tags` 把兩邊的 ID 配起來。同一篇筆記可以有好幾個標籤，同一個標籤也能給不同筆記使用，關聯表的複合主鍵還能避免同一組關係重複出現。我也注意到分類刪除時不一定要把筆記一起刪掉，使用 `ON DELETE SET NULL` 可以保留筆記，只把分類關聯清掉。這樣的設計比較能保護原本的內容；以後如果資料有重要的從屬關係，我會先想清楚刪除一邊時另一邊應該怎麼處理。

**心得（View 與 Function）**：原本我會把 View 想成另一張資料表，實際看過 `vd_subclass` 後，才了解它是把常用查詢整理成可重複使用的入口，呈現的是查詢結果，不是另外複製一份資料。API 使用這個 View，就不必在每個地方重寫相同的 JOIN。新增分類時，`insertclass` 會一起檢查父分類、建立關係並更新路徑；把這些步驟放在資料庫 function 和同一個交易裡，比較能避免只完成一半的狀況。我也理解到，API 帳號不一定需要直接修改所有資料表，只開放讀取 View 和執行指定 function，就能完成需要的功能，也比較不會因為程式出錯而改到不相關的資料。這讓我開始把權限也當成資料庫設計的一部分，而不只是「讓程式連得上」就好。

## W06：身份驗證（JWT / OAuth2）

**我做了什麼**：Google OIDC 登入，`members` 表（`google_sub UNIQUE`、`is_active`），本系統簽發短效 JWT 放 HttpOnly cookie，保護 Notes 與 class API（commit 10-13）。

**驗收**
- [x] Google 登入、第一次新增會員、再次登入只更新
- [x] JWT 保護需要登入的端點（未登入 `/api/auth/me` 回 401）
- [ ] Demo 時需在 `.env` 設好 Google OAuth

**心得**：Google 登入接上 Notes API 後，我開始分得清楚 Authentication 和 Authorization：前者確認「使用者是誰」，後者決定「這個使用者可以做什麼」。Google OIDC 負責確認 Google 帳號身分，系統再用穩定的 Google `sub` 找到或建立自己的會員，並簽發本系統使用的短效 JWT。受保護的 API 不只檢查 token，也會確認會員仍存在且帳號啟用，所以停用會員後，舊 token 也不應繼續取得資料。JWT 放在 HttpOnly cookie 時，前端 JavaScript 不能直接讀取它，降低被腳本偷走的風險；但瀏覽器會自動附上 cookie，因此正式環境仍要使用 HTTPS，並了解 SameSite 和 CSRF 防護。登入成功不代表所有 API 都可以任意使用，身分確認、權限檢查和安全保存 token 是不同但都重要的步驟。

## W07：EER Model and AI Gen Data

**我做了什麼**：整理 EER 與分類模型說明（`W07_W08_EER_SCHEMA.md`，10-31）。

**驗收**
- [x] 能解釋 `class / inheritance / object / co` 的關係
- [ ] 建立 `academic_eer` schema 並用 AI 產生測試資料

**心得**：看到本專案的 `inheritance` 這個表名時，我一開始可能會把它和物件導向的「繼承」聯想在一起；但這裡它記錄的是分類節點之間的父子關係。`class` 保存分類，`object` 保存一般內容，而 `co` 把內容連到分類。把四張表放在一起看，我比較能理解為什麼關係本身也需要一張表保存：同一個物件可以放在不同分類，同一個分類也能有很多物件。主鍵和外鍵可以防止重複關係或指向不存在的資料，但它們不會自動檢查所有規則，例如分類是否形成循環、路徑欄位是否一直和關係一致。畫好資料模型後，還要確認資料庫真正設定了哪些限制，以及哪些規則仍需要程式或 function 處理。

## W08：Schema and Reuse Data Views

**我做了什麼**：從 FastAPI endpoint 追到 repository 再到 `public.vd_subclass`；分辨 Database / Schema / Table / View 與各自權限。

**驗收**
- [x] 用完整名稱 `public.xxx`，了解 `search_path`
- [x] API 重用 view 的查詢結果
- [ ] 用獨立 schema 隔離 data model

**心得**：到了 Schema 這部分，我才比較看懂 PostgreSQL 裡各個名稱的層次：連線時先選 Database，Schema 則是在 Database 裡整理資料表、View 和其他物件的命名空間。查詢寫成 `public.class` 這種完整名稱，比只寫 `class` 清楚；省略 Schema 時，PostgreSQL 會依 `search_path` 尋找，可能找到不同位置的同名物件。專案裡的 `vd_subclass` 把分類父子關係整理成固定欄位，API repository 用它查詢時，就能重用相同的結果格式，不需要每個 endpoint 都重新拼 JOIN。我也從 API 一路看到 SQL 查詢，了解使用參數傳入 ID 和直接把輸入拼進 SQL 不一樣。權限方面，能使用 Schema 不等於能讀取裡面的資料；API 帳號應只拿到實際需要的 View、欄位或 Function 權限。資料重用和最小權限可以一起設計，讓 API 比較簡單，也減少不必要的資料存取。

## W09：進階查詢：分頁、篩選、搜尋

**我做了什麼**：寫了作業說明與心得草稿（`W09_APPOINTMENT_RESERVATION.md`、`LEARNING_LOG.md`，11-06）。程式尚未實作。

**驗收**
- [ ] `page`、`size`、`total`、`total_pages` 分頁 API
- [ ] 動態篩選與 keyword 搜尋，使用 Parameterized Query
- [ ] `EXPLAIN (ANALYZE, BUFFERS)` 比較 table / view / index

**心得**：這週我讀過課綱，知道分頁 API 要回傳 `total` 和 `total_pages`，篩選和搜尋要用 Parameterized Query 才不會有 SQL Injection，也知道 VIEW 不一定比直接查 TABLE 快，要用 `EXPLAIN` 實際量測。程式還沒有實作，這是我之後要補的部分。

## W10：錯誤處理、Logging、Middleware

**我做了什麼**：`psql/w10_logging.sql` 建立 `api_sessions` 與 `api_logs`（1:N、`jsonb`、3 個 index，API 帳號對 log 只有 `INSERT`）。Exception handler 與 middleware 尚未寫進程式。

**驗收**
- [x] PostgreSQL log 資料表
- [ ] 統一錯誤格式的 exception handler
- [ ] Request ID middleware 寫入 log

**心得**：我先把 log 的資料表設計好：`api_logs` 用 `session_id` 連到 `api_sessions`，API 帳號只給 `INSERT` 權限，避免 log 被修改或刪除。我也理解 Middleware 負責追蹤每一個請求，Exception Handler 負責在出錯時回傳一致的格式。這兩個還沒有寫進程式。

## W11：Docker 化

**我做了什麼**：整理作業說明（`W11_DOCKER_ASSIGNMENT.md`，11-23）。

**驗收**
- [ ] Dockerfile 與 docker-compose 一鍵啟動

**心得**：我整理了 Docker 作業的說明，知道 Docker 可以讓專案在不同電腦用同樣的環境啟動，減少「我的電腦可以跑、別人的不行」的問題。Dockerfile 和 docker-compose 還沒有完成。

## W12：部署與整合專題

**我做了什麼**：整理作業說明（`W12_FINAL_PROJECT_ASSIGNMENT.md`，11-23）；`tests/` 有 3 個測試檔。

**驗收**
- [x] pytest 可執行（認證、class 與 note schema 測試）
- [ ] 前端 → API → DB 完整流程（目前首頁只有登入登出）
- [ ] 公開部署網址 Smoke Test

**心得**：目前 pytest 可以跑認證和 schema 的測試，但前端到資料庫的完整流程和公開部署還沒完成。我學到測試可以幫我確認改了程式之後，原本的功能沒有壞掉。

## 附錄：我遇到的 PostgreSQL 問題（2026-12-05）

| 問題 | 原因 | 解法 |
|---|---|---|
| `psql` 無法辨識 | `C:\Program Files\PostgreSQL\18\bin` 不在 PATH | 加進使用者 PATH，重開視窗 |
| 忘記 `postgres` 密碼 | 安裝時沒記下 | 系統管理員視窗：備份並暫改 `pg_hba.conf` 為 trust → 重啟服務 → `ALTER USER postgres PASSWORD` → 還原 → 再重啟 |
| `Restart-Service` 無法開啟服務 | 視窗不是系統管理員 | 用系統管理員開；變數不會帶到新視窗 |
| 找不到 `psql/createdb.sql` | VS Code 資料夾樹收起來 | 專案資料夾執行 `code .` 並展開 |
| `ModuleNotFoundError: psycopg` | venv 沒啟動 | `Set-ExecutionPolicy -Scope CurrentUser RemoteSigned` 後啟動 venv |
