# W11 作業：用 Docker 啟動 FastAPI 專案

## 作業目標

把目前的 FastAPI 專案包成 Docker image，並用 Docker Compose 啟動。完成後，即使不在主機上啟動 Python 虛擬環境，也能開啟網站、API 和 Swagger 文件。

本作業**只容器化 FastAPI**，繼續使用既有的 PostgreSQL，不要另外建立一個空白資料庫容器。這樣可以練習容器和主機之間的網路，也避免誤以為 image 或 container 就是資料庫備份。

## 開始前

1. 確認 W1–W10 的程式在本機正常，並記錄 `/api/health`、首頁和一個需要資料庫的 API 的結果。
2. 確認 Docker Engine 已啟動：

   ```powershell
   docker version
   docker compose version
   docker run --rm hello-world
   ```

3. 確認 PostgreSQL 正在執行，並且知道目前 `.env` 使用的資料庫名稱。
4. 如果 Windows 本身是跑在 QNAP 虛擬機裡，Docker Desktop/WSL 2 可能需要巢狀虛擬化；無法啟動時先詢問老師，不要反覆重裝。可以改用獨立 Ubuntu VM 上的 Docker Engine。

## 作業任務

### 1. 建立 Dockerfile

在專案根目錄建立 `Dockerfile`，至少要做到：

- 使用適合本專案 Python 版本的官方 slim image。
- 從 `requirements.txt` 安裝相依套件。
- 將 `app/` 和 `public/` 複製進 image。
- 讓容器以非 root 使用者執行。
- Uvicorn 綁定 `0.0.0.0`，使用專案的 7777 port。
- 不使用 `--reload`。

### 2. 建立 `.dockerignore`

排除不應進入 build context 的檔案，至少包括：

```text
.git
.env
.env.*
venv
.venv
__pycache__
*.pyc
*.log
*.dump
```

確認 `.env`、虛擬環境和資料庫備份不會被複製進 image。

### 3. 建立本機 Docker 環境設定

建立未納入 Git 的 `.env.docker`，參考 `.env.example` 填入必要設定。需特別確認：

- Docker Desktop 中，`localhost` 指向容器本身；連主機上的 PostgreSQL 時，使用 `host.docker.internal`。
- 如果使用 Ubuntu VM + Docker Engine，改用 Windows PostgreSQL 主機在 VM 網路上可到達的 IP，不要照抄 `host.docker.internal`。
- 本機 HTTP 測試可設定 `AUTH_COOKIE_SECURE=false`；正式 HTTPS 環境必須改為 `true`。
- JWT、Session 和 Google OAuth secret 使用自己的本機設定，不要貼在作業、截圖或 GitHub。
- `.env.docker` 不可提交；可以提交不含真實密碼的 `.env.docker.example`。

### 4. 建立 Compose 設定

建立 `compose.yaml`，描述單一 `api` service：

- 使用根目錄 Dockerfile 建置。
- 從 `.env.docker` 讀取環境變數。
- 將主機 `127.0.0.1:7777` 對應到容器的 `7777`，只供本機驗證。
- 設定 `restart: unless-stopped`。
- 不建立 PostgreSQL service；資料仍存於原本 PostgreSQL。

### 5. 建置與操作

在專案根目錄執行：

```powershell
docker compose config --quiet
docker compose build
docker compose up -d
docker compose ps
docker compose logs --tail 100 api
```

停止及移除容器時使用：

```powershell
docker compose down
```

不要使用 `docker compose down -v`，也不要刪除主機 PostgreSQL 的資料目錄。

### 6. 驗證容器功能

在瀏覽器確認：

- `http://127.0.0.1:7777/` 首頁可開啟。
- `http://127.0.0.1:7777/api/health` 回傳健康狀態。
- `http://127.0.0.1:7777/api/docs` 可開啟 Swagger。
- 至少一個需要 PostgreSQL 的 API 可正常查詢。
- Google 登入如未設定本機 OAuth callback，請在報告說明未測原因，不可假稱成功。

確認容器能連資料庫時，記錄查到的 database/user 名稱即可，不要截圖或輸出密碼：

```powershell
docker compose exec api python -c "import os, psycopg; c=psycopg.connect(os.environ['DATABASE_URL'], connect_timeout=3); print(c.execute('SELECT current_database(), current_user').fetchone()); c.close()"
```

## 繳交內容

提交下列檔案：

- `Dockerfile`
- `.dockerignore`
- `compose.yaml`
- `.env.docker.example`（只有欄位與假資料，不含任何真實 secret）
- 更新後的 README，說明建置、啟動、停止和環境設定方式
- `W11_REPORT.md`，依下方格式記錄結果

### W11_REPORT.md 格式

```text
# W11 Docker 作業紀錄

## 使用環境
- Docker Desktop + WSL 2 或 Ubuntu VM：
- Docker / Compose 版本：

## 實作結果
- Image 是否建置成功：
- Container 是否正常啟動：
- 首頁、health、docs 結果：
- PostgreSQL API 結果：

## 遇到的問題
- 現象：
- 我如何檢查：
- 最後如何處理：

## 我學到的事
- Container 的 localhost 和 Windows 主機的 localhost 有什麼不同？
- 為什麼容器刪除後不能把資料庫資料一起刪掉？
- 我如何確認 secret 沒有進入 Git 或 image？
```

## 驗收標準（100 分）

| 項目 | 配分 |
|---|---:|
| Dockerfile 可成功建置，容器以非 root 啟動 | 25 |
| Compose 設定正確，API port 可從本機使用 | 20 |
| 首頁、health、docs 和 PostgreSQL API 驗證完成 | 25 |
| `.dockerignore`、環境變數與 secret 管理正確 | 20 |
| README 和 W11_REPORT 清楚記錄操作與觀察 | 10 |

若實驗環境因巢狀虛擬化或硬體限制而無法執行 Docker，請附上錯誤畫面、已做的檢查和替代方案；誠實記錄環境限制，不要把未成功的項目勾成完成。
