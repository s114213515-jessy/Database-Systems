# ai.md：AI 學習心得

> 課程：FastAPI + PostgreSQL 後端系統開發（W01–W12）
> GitHub：https://github.com/s114213515-jessy/Database-Systems
> 資料庫部分請見 [psql.md](psql.md)

## 1. 前言

這學期我照老師的課綱，從 W01 的 FastAPI 專案骨架做到 W06 的 Google 登入，過程中一直用 AI 協助寫程式、除錯和理解觀念。我的專題是「客服諮詢分析平台」，我負責後端處理。

<!-- 【請補充】平台要分析哪些客服資料、後端負責哪些 API 或資料表，一到兩句即可。 -->

我的學習分成兩個階段：

1. **9 月到 11 月：跟著課綱用 AI coding 完成功能。** commit 紀錄從 09-21 的 W1 專案骨架，到 10-13 的 W6 Google 登入，再到 11 月整理 W9–W12 的作業說明。
2. **12 月：為了 Demo，從 W1 重新一步一步自己操作。** 這次我把 AI 當成家教，看不懂的畫面或錯誤訊息就截圖問，並請它把我遇到的問題記下來，方便之後複習。

## 2. 依課綱的學習歷程

| 週次 | 課綱主題 | 我的產出（commit 日期） | AI 怎麼幫我 |
|---|---|---|---|
| W01 | FastAPI 專案架構 | 專案骨架、`/health`、`/docs`（09-21） | 產生 `.gitignore`；設定 PowerShell 能跑 `.ps1`；12 月重學時解釋 Server response 和 422 |
| W02 | PostgreSQL 連線 | 資料庫連線、`notes` 表與 API（09-22） | 帶我處理 psql 找不到、忘記密碼、venv 無法啟動 |
| W03 | Web App + API | `run.bat`、`/api` 路徑、靜態檔白名單（09-22、09-28） | 帶我用 F12 Network 對照每個請求和 `main.py` |
| W04 | CRUD API | Notes CRUD（09-29） | 照課綱讓 AI 加入 CRUD，再另開視窗請 AI 解釋改了哪些程式 <!-- 【請補充】實際問了什麼 --> |
| W05 | View | 分類與標籤、View 與 Function API（10-06、10-13） | 課綱要求 AI 把 MSSQL 寫法改成 PostgreSQL <!-- 【請補充】 --> |
| W06 | JWT / OAuth2 | Google OIDC 與 JWT（10-13） | <!-- 【請補充】怎麼請 AI 協助設計和 debug 登入流程 --> |
| W07–W08 | EER、Schema、View 重用 | EER 與 Schema 說明文件（10-31） | <!-- 【請補充】 --> |
| W09 | 分頁、篩選、搜尋 | 作業說明與心得草稿（11-06） | <!-- 【請補充】 --> |
| W10 | 錯誤處理、Logging | logging 教材與 SQL（11-10） | <!-- 【請補充】 --> |
| W11–W12 | Docker、部署 | 作業說明（11-23） | <!-- 【請補充】 --> |

## 3. 我向 AI 提問的方式

我最有效的問法是「附上畫面截圖，說出我卡在哪一步，再問一個具體的問題」，而不是只問「為什麼不能跑」。

1. **截圖加一句話說明卡點。** psql 顯示「無法辨識」時，我截圖 PowerShell 畫面，AI 從錯誤訊息看出 PostgreSQL 已經裝了、只是沒加進 PATH。
2. **針對看不懂的那一段追問。** AI 解釋 `/docs` 的 Server response 時，我把那段引用回去說「這部分不太懂」，AI 改用餐廳點餐比喻：點餐單是 request，餐點是 body，附的小紙條是 headers，店員說好就是 200。
3. **告訴 AI 我的位置和環境。** 我問「這些是寫在 VS Code 還是 PowerShell」，也提供 `psql.exe` 的完整路徑，讓 AI 給出符合我電腦的指令，而不是通用答案。
4. **先動手實驗，再問原因。** 我在 `/docs` 把 price 送成 `"abc"`，拿到 422 後才問為什麼，因此理解 Pydantic 會在函式執行前先檢查型別。
5. **要求 AI 照我的需求整理筆記。** 我請 AI 只記兩件事：教材的順序與內容、我自己遇到的瓶頸與問題，並且等我做完才產出，不要重抄老師的教材。

### 我也學到要檢查 AI 的答案

- AI 一開始說教材只有 W1–W6，我提醒它課綱其實到 W11 之後，它才找到完整的課綱。AI 也會漏看資料，所以我要自己核對。
- 課綱 W09 提醒「不要只相信 AI 說 VIEW 比較快」，要用 `EXPLAIN` 實際量測。
<!-- 【請補充】自己發現 AI 給錯答案或錯程式的例子 -->

## 4. 我實際對 AI 說的話

以下是我和 AI 對話的原文（只修正錯字），依時間排列，右欄是 AI 回應後我得到的結果。

### 2026-12-05：為了 Demo 從 W1 重新學

| 我對 AI 說的話 | 結果 |
|---|---|
| 「那我們先從第1週開始製作 今天抓一個預期成果是學到第6週有可能嗎 4小時」 | AI 照課綱排出 W1→W6 的順序，從建立 venv 開始 |
| 「請問你說明的這些等等能再幫我記起來方便我未來複習嗎」 | AI 開始做複習筆記 |
| 「你不應該先寫的 我並未回饋給你我遇到的心得與瓶頸 我不需要你重複再寫一次老師的教材 我需要你幫我收集我遇到的問題與疑問 讓我方便日後的學習!」 | AI 一開始抄了教材，我糾正它，筆記改成記錄我自己的問題 |
| 「筆記需要記得的東西如下：1.教材順序與內容 2.我遇到的瓶頸與問題」 | 筆記範圍定下來 |
| 「請都不要先寫 請先等我製作完畢再產出筆記」 | AI 改成邊做邊記錄，做完才整理 |
| （引用 AI 對 Server response 的解釋）「這部分不太懂」 | AI 改用餐廳點餐比喻重新解釋 request、body、headers、200 |
| 「post在哪裡呀 我找不到」 | AI 告訴我 `POST /api/items` 在 `/docs` 最下面的 default 區塊 |
| 「那剛剛那一串需要改回來嗎」 | AI 說明 `/docs` 的測試不會存資料，不用改回 |
| 「有安裝過了」＋提供 `C:\Program Files\PostgreSQL\18\bin\psql.exe` 路徑 | AI 判斷是 PATH 沒設定，教我加進 PATH |
| 「psql/createdb.sql 找不到」＋截圖 | 發現是 VS Code 資料夾樹收起來 |
| 「這些是寫在vs code 還是powershell」 | AI 說明哪些指令在 PowerShell、哪些在 VS Code 終端機 |
| 「他都沒有問我 yes/no」 | AI 解釋 `Set-ExecutionPolicy -Scope CurrentUser` 不跳確認是正常的 |
| 「其實我不在乎要讀到幾點 我慢慢學你慢慢教 至少要完全搞懂demo 才是我最重要的任務」 | AI 放慢速度，每一步都解釋原因 |

### 2026-12-15：準備這份心得

| 我對 AI 說的話 | 結果 |
|---|---|
| 「我背景不是有上傳老師給的前後端資料教材嗎」 | AI 只找到 W1–W6 |
| 「明明有w1-w11」 | AI 重新找，才找到完整的 W01–W12 課綱。我學到 AI 會漏看，要自己核對 |

### 用 VS Code 的 AI 寫程式時

<!-- 【請補充】貼上你在 VS Code（Copilot / Claude）實際打的 prompt 原文，例如 W4 加 CRUD、W5 改 MSSQL 為 PostgreSQL、W6 Google 登入、產生 ai.md 時說的話 -->

| 週次 | 我對 AI 說的話 | 結果 |
|---|---|---|
| W04 | 【請補充】 | |
| W05 | 【請補充】 | |
| W06 | 【請補充】 | |

## 5. 課綱指定問題

> W09 和 W10 的程式我還沒實作完成，以下先依課綱內容和專案裡已有的 SQL 回答觀念；做完後要用自己的實測結果修改。<!-- 【請用自己的話改寫】 -->

### W09 §10

1. **AI 產生的 SQL 如何避免 SQL Injection？** 一律用 Parameterized Query（psycopg 的 `%s` 參數），不把使用者輸入用字串拼進 SQL。專案的 repository 傳 ID 就是用參數。AI 產生的 SQL 我要檢查有沒有 f-string 拼接。
2. **為何 VIEW 不一定比直接查 TABLE 快？** VIEW 只是存起來的查詢，執行時還是會展開成原本的 JOIN，不會自動變快；真正影響速度的是 index 和執行計畫，要用 `EXPLAIN (ANALYZE, BUFFERS)` 量測。
3. **哪些邏輯放 VIEW、哪些放 FastAPI？** 固定、重複使用的 JOIN 放 VIEW（例如 `vd_subclass`）；參數驗證、身分驗證、動態篩選條件和 JSON 回應放 FastAPI。
4. **100 萬筆時 OFFSET 分頁的問題？** OFFSET 越大，資料庫要先掃過並丟掉越多筆，後面的頁數會越來越慢；資料有新增或刪除時頁面內容也會位移。可以改用 Cursor（以上一頁最後一筆的排序值往下查）。
5. **本週自己發現、修正或驗證了哪些 AI 程式問題？** <!-- 【請補充】 -->

### W10 §13

1. **Middleware 與 Exception Handler 的差異？** Middleware 包住每一個 request，負責追蹤（Request ID、計時、記錄）；Exception Handler 只在發生錯誤時接手，負責回傳一致的錯誤格式。
2. **為何需要 Request ID 與 Session ID？** Request ID 追單一次請求；Session ID 把同一個使用者的多次請求串起來。專案的 `api_logs.session_id` 連到 `api_sessions`，`request_id` 另外建 index。
3. **`async def` 與 BackgroundTasks 的差異？** `async def` 讓函式在等待 I/O 時不卡住伺服器，但仍在回應前執行完；BackgroundTasks 在回應送出之後才執行。
4. **BackgroundTasks 保證 log 一定寫入嗎？** 不保證。伺服器重啟或資料庫寫入失敗時 log 可能遺失；重要的稽核紀錄需要可靠的佇列、重試和告警。
5. **為何不記錄 JWT、Cookie、Password？** log 通常有較多人能讀，記下這些等於把登入憑證外洩，別人可以拿來冒用身分。
6. **PostgreSQL 暫時無法連線時？** 需要資料庫的 API 會失敗，應回傳統一格式的 500/503 而不是暴露錯誤細節；背景 logging 寫入失敗不應讓已完成的回應失敗，但那筆 log 會遺失。目前專案資料庫斷線時只回一般的 500。
7. **AI 產生的 Logging 程式碼有哪些資安問題？** <!-- 【請補充】實際檢查結果；可對照 OWASP：敏感資料外洩、Log Injection、Session Hijacking、log 存取權限 -->

## 6. 我遇到的問題與解法（2026-12-05 重新操作）

| 週次 | 卡住的地方 | 原因 | 怎麼解決 | 我學到的 |
|---|---|---|---|---|
| W1 | 建 venv「存取被拒」，找不到 `Activate.ps1` | 用系統管理員開 PowerShell，位置在 `C:\WINDOWS\system32` | 改用一般 PowerShell，先 `cd` 到專案 | 執行指令前先確認自己在哪個資料夾 |
| W1 | 改了 `main.py` 伺服器卻沒變 | 改的是 GitHub 網頁上的檔案 | 改 VS Code 裡的本機檔案 | 執行中的伺服器讀的是本機檔案 |
| W1 | `/docs` 找不到 `POST /api/items` | 它在頁面最下面的 default 區塊 | 捲到底 | `/docs` 會依分類分組 |
| W1 | 把 Responses 當成執行結果 | Responses 是說明書，Server response 才是這次結果 | 看 Curl、Request URL 和時間 | 分清楚「可能的回應」和「實際的回應」 |
| W1 | price 填 `"abc"` 得到 422 | Pydantic 先驗證型別 | 理解 422 是正常的 | 驗證在進到程式之前就發生 |
| W2 | `psql` 無法辨識 | bin 不在 PATH | 把 bin 加進 PATH | 安裝了不代表系統找得到 |
| W2 | 忘記 postgres 密碼 | 安裝時沒記下 | 暫改 `pg_hba.conf` 為 trust 重設後還原 | 重啟服務要系統管理員；變數不會帶到新視窗 |
| W2 | VS Code 顯示 5 個問題 | 直譯器選到 conda 的 `tickets` | 狀態列重選 venv | 直譯器要對應專案的 venv |
| W2 | `Activate.ps1` 被擋、找不到 psycopg | 指令碼執行已停用 | `Set-ExecutionPolicy -Scope CurrentUser RemoteSigned` | Process 範圍的 Bypass 只對那個視窗有效 |
| W3 | `/api/auth/me` 回 401 | 還沒登入 | 理解是預期結果 | 用 F12 Network 對照請求與程式 |

<!-- 【請補充】W4–W11 自己卡住的地方 -->

## 7. 心得與反思

這學期我最大的收穫是：AI 能幫我很快寫出可以執行的程式，但「程式能跑」不等於「我懂」。為了 Demo 從 W1 重新自己操作時，我才發現很多卡住的地方不是程式碼，而是環境：資料夾位置、PATH、權限、直譯器。這些 AI 一開始看不到，要我截圖、說清楚我在哪裡，它才給得出對的答案。

我也發現只看 AI 的解釋不夠，要自己動手實驗。故意傳錯的 price 看 422、開 F12 Network 看每個請求對應到哪一行程式，這樣學到的比直接讀答案記得更清楚。AI 也會漏看或說錯，所以我要保留自己核對的習慣。

以後我會繼續用「先做、再問、再記下來」的方式學習，把自己遇到的問題留成紀錄，而不是只留 AI 產生的程式。

<!-- 【請用自己的話修改這段，可加上對「客服諮詢分析平台」後端的想法】 -->
