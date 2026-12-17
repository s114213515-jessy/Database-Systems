https://github.com/s114213515-jessy/Database-Systems

# psql.md：PostgreSQL 學習紀錄

> 課程：FastAPI + PostgreSQL 後端系統開發（W01–W12）
> 資料庫：PostgreSQL 18（本機 Windows）／開發資料庫 `fastapi_dev`／API 帳號 `dev_user`
> 所有 SQL 都在 repo 的 [`psql/`](psql/) 資料夾，每個檔案都可以重複執行（`IF NOT EXISTS`）。

<!-- 【請補充】我的專題「客服諮詢分析平台」預計會用到哪些資料表（例如客服紀錄、客戶、分類、分析結果），一到兩句即可。 -->

## 1. 資料表總覽（依課綱週次）

| 週次 | SQL 檔 | 建立的物件 | 重點 |
|---|---|---|---|
| W02 | `psql/createdb.sql` | `fastapi_dev`、`dev_user`、`notes` | 不用 `postgres` 超級使用者開發，另建帳號並只給需要的權限 |
| W04 | （沿用 `notes`） | Notes CRUD API | `POST/GET/PUT/DELETE` 對應 `INSERT/SELECT/UPDATE/DELETE`，找不到回 404 |
| W05 | `psql/w05_relations.sql` | `categories`、`tags`、`note_tags` | 一對多用外鍵、多對多用關聯表 |
| W05 | `psql/academic.sql` | `class`、`inheritance`、`object`、`co`、`insertclass()`、`vd_subclass` | View 重用查詢、Function 把多個步驟放進同一個交易 |
| W06 | `psql/w06_auth.sql` | `members` | 以 Google `sub` 當唯一識別，`is_active` 控制帳號停用 |
| W10 | `psql/w10_logging.sql` | `api_sessions`、`api_logs` | 1:N 關聯、`jsonb` 結構化 log、依查詢需求建 index |

## 2. 各週學到的 SQL 觀念

### W02：建立資料庫與帳號
```sql
CREATE DATABASE fastapi_dev;
CREATE USER dev_user WITH PASSWORD '...';   -- 真正密碼放 .env，不進 GitHub
GRANT USAGE, CREATE ON SCHEMA public TO dev_user;
```
- `notes`：`id SERIAL PRIMARY KEY`、`title VARCHAR(200) NOT NULL`、`content TEXT`、`created_at TIMESTAMPTZ DEFAULT CURRENT_TIMESTAMP`。
- 用 `SERIAL` 時，API 帳號還需要 `USAGE, SELECT ON SEQUENCE notes_id_seq` 才能新增資料。
- 再跑一次 `createdb.sql` 出現 already exists 是正常的，代表之前已經建過。

### W05：一對多與多對多
- `notes.category_id → categories.id`，`ON DELETE SET NULL`：刪掉分類時保留筆記，只清掉關聯。
- `note_tags(note_id, tag_id)` 複合主鍵，避免同一組關係重複；兩邊都是 `ON DELETE CASCADE`。
- 在常用來查詢的外鍵欄位加 index：`notes_category_id_idx`、`note_tags_tag_id_idx`。

### W05：View 與 Function
```sql
CREATE OR REPLACE VIEW public.vd_subclass AS
SELECT p.cid AS pcid, p.name AS parent_name, c.cid AS cid, c.name AS child_name
FROM public.class p
JOIN public.inheritance i ON i.pcid = p.cid
JOIN public.class c ON c.cid = i.ccid;
```
- View 不是另一張表，而是把常用的 JOIN 存成一個查詢入口，API 不用每次重寫。
- `insertclass()` 在同一個交易裡檢查父分類、新增分類、建立關係並更新路徑，避免只做一半。
- 最小權限：API 帳號只拿到 `SELECT` view、部分欄位的 `SELECT`、以及 `EXECUTE` function，而不是整張表的寫入權。

### W06：會員資料表
- `google_sub UNIQUE`：第一次登入新增，再次登入只更新，不會重複建立會員。
- API 除了驗 JWT，也會查 `is_active`，停用的會員舊 token 也拿不到資料。

### W07–W08：EER 與 Schema
- `inheritance` 在這裡記錄的是分類的父子關係，不是物件導向的繼承。
- 寫 `public.class` 這種完整名稱比只寫 `class` 清楚；省略 schema 時 PostgreSQL 依 `search_path` 尋找。
- Schema 的 `USAGE`、View 的 `SELECT`、Function 的 `EXECUTE` 是不同的權限。
<!-- 【請補充】有沒有實際建立 academic_eer schema、用 AI 產生測試資料？產生了多少筆？ -->

### W09：分頁、篩選、搜尋
<!-- 【請補充】目前 repo 尚未實作。若有做，寫下 LIMIT/OFFSET 的 SQL 和 EXPLAIN (ANALYZE, BUFFERS) 的比較結果。 -->

### W10：Logging 資料表
- `api_logs.session_id → api_sessions.id`（1:N，`ON DELETE SET NULL`）。
- `duration_ms CHECK (duration_ms >= 0)`、`details jsonb` 存結構化資訊。
- 依查詢方式建 index：`created_at`、`(session_id, created_at)`、`request_id`。
- API 帳號對 `api_logs` 只有 `INSERT`，不能改或刪 log。
<!-- 目前只有 SQL，FastAPI middleware 尚未寫入這兩張表。 -->

## 3. 我實際遇到的 PostgreSQL 問題（2026-12-05 重新操作時）

| 問題 | 原因 | 解法 |
|---|---|---|
| PowerShell 顯示 `psql` 無法辨識 | PostgreSQL 18 有裝，但 `C:\Program Files\PostgreSQL\18\bin` 不在 PATH | 把 bin 加進使用者 PATH，重開視窗 |
| 忘記 `postgres` 密碼 | 安裝時沒記下 | 系統管理員視窗：備份 `pg_hba.conf` → 暫改 `trust` → 重啟 `postgresql-x64-18` → `ALTER USER postgres PASSWORD` → 還原 `pg_hba.conf` → 再重啟 |
| `Restart-Service` 無法開啟服務 | 視窗不是系統管理員 | 用系統管理員開 PowerShell；`$hba` 這類變數不會帶到新視窗，要重設 |
| 找不到 `psql/createdb.sql` | VS Code 資料夾樹收起來 | 在專案資料夾執行 `code .`，展開 `psql` |
| `db_test.py` 出現 `ModuleNotFoundError: psycopg` | venv 沒啟動，用到系統 Python | `Set-ExecutionPolicy -Scope CurrentUser RemoteSigned` 後啟動 venv，連線成功 |

## 4. 常用指令

```powershell
psql -U postgres -d postgres -f .\psql\createdb.sql
psql -U postgres -d fastapi_dev -f .\psql\w05_relations.sql
psql -U postgres -d postgres -v DBName=fastapi_dev -f .\psql\academic.sql
python .\app\core\db_test.py      # 連線成功: fastapi_dev
```

```sql
\dt          -- 列出資料表
\dv          -- 列出 view
\d notes     -- 看資料表結構
SELECT current_database(), current_user;
```
