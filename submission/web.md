https://github.com/s114213515-jessy/webui-lab

# web.md：Web Programming 實作 學習紀錄

> 依老師教材 `WEB_PROGRAMMING_COURSE.md` W01–W12 的順序，每週寫：我做了什麼、驗收狀況、心得。
> AI 使用方式與我實際對 AI 說的話另見 [webAI.md](webAI.md)；每週詳細紀錄在 repo 的 `LEARNING_LOG.md`，課程頁在 `public/w01.html`～`w09.html`。
> 驗收狀態依 GitHub commit 與本機專案判斷：[x] 完成、[ ] 未完成或待確認。


## W01：環境與 Git

**我做了什麼**：在 Users 權限下用 Node.js ZIP 版安裝並加入使用者 PATH，設定 Git 身分，建立 `webui-lab`、先寫 `.gitignore` 再建 `README.md` 與 `index.html`，推上 GitHub（commit 09-29、09-30）。

**驗收**
- [x] `node --version`、`npm --version`、`git --version` 都有輸出
- [x] 專案資料夾建在 `code` 下，VS Code 能開啟
- [x] `.gitignore` 是第一個建立的檔案
- [x] `git log --oneline` 看得到第一個 commit
- [x] GitHub 上看得到 repo 與 README

**心得**：一開始 PowerShell 找不到 `node`，我以為沒裝好，後來才知道是 PATH 還沒設定，或 VS Code 沒重開讀不到新的環境變數。PowerShell 擋下 `npm.ps1` 時，改用 `npm.cmd` 就能執行，不需要把整台電腦的執行原則放寬。Git 的部分我學到要先 `git status` 看改了什麼，再 add、commit、push，本機有 commit 不代表 GitHub 已經更新。`.gitignore` 要先寫，因為它只能擋住還沒被追蹤的檔案，已經上傳的密碼不會因為後來加進 `.gitignore` 就消失。

## W02：Web UI 與 HTML

**我做了什麼**：規劃「WKE 教務系統」儀表板的範圍與 MVP，用 `header`、`nav`、`main`、`section` 等語意化標籤建立骨架（commit 09-30）。

**驗收**
- [x] 首頁使用語意化標籤，不是整頁 `div`
- [x] 寫下網站要解決的問題與核心功能（`README.md`）

**心得**：老師這週的 AI 問題是「為什麼不應該整個網站全部用 `<div>`」。我理解到 HTML 標籤不只是讓畫面出現，也在說明內容之間的關係：導覽放 `nav`、主要內容放 `main`，別的開發者和螢幕閱讀器都比較容易看懂。標題層級也要照內容結構，不是為了字大一點才用 `h1`。規劃網站時我先從「教務人員要快速找到常用功能」出發，把範圍限制在能展示的 MVP，不把登入、資料庫這些還沒做的東西說成已完成。

## W03：從本機開發到公開部署

**我做了什麼**：用 FastAPI + uvicorn 寫 `server.py` 提供 `public/` 靜態網站，靜態檔只開放 `.html`、`.css`、`.svg` 與 `js/`、`json/` 目錄（commit 09-30）。

**驗收**
- [x] 本機 `127.0.0.1` 能開啟首頁
- [ ] 學校 `https://demo.wke.csie.ncnu.edu.tw/<學號>/` 可公開存取

**心得**：我學到一個請求會經過好幾層：瀏覽器送出請求、uvicorn 接收、FastAPI 的 `StaticFiles` 找到檔案再回傳。首頁能開但 CSS 沒載入，問題可能是資源路徑，不一定是伺服器沒啟動；本機正常但公開網址失敗，就要去查 IIS 反向代理和子路徑。`127.0.0.1` 只有自己電腦能連，「自己能開」和「可以安全地給別人連」是兩件事。

## W04：CSS 版面與 RWD

**我做了什麼**：依 mobile first 原則把首頁改成 Header、Sidebar、Main 三區，Sidebar 讀 `json/teacher_ops.json`，Main 的卡片讀 `json/dashboard_cards.json`，CSS 依區塊拆成多個檔案，互動放在 `js/app.js`（commit 09-30）。

**驗收**
- [x] 手機、平板、桌機寬度都不跑版
- [x] Sidebar 項目與 Dashboard 卡片由 JSON 產生
- [x] 用 `<base href>` 修正子路徑下 JSON 讀不到的問題

**心得**：我開始先看內容怎麼排，再決定用 Grid 還是 Flexbox：側欄加主內容這種二維排版用 Grid，按鈕列這種單一方向用 Flexbox。`box-sizing: border-box` 讓我比較好算卡片寬度。Mobile first 不是把桌機畫面縮小，而是先讓手機上的閱讀順序和按鈕好用，再在寬螢幕加上側欄。斷點設好後還是要拖瀏覽器寬度或開裝置工具列實際看，不能只相信寫了 media query 就沒問題。

## W05：JavaScript DOM 操作與事件處理

**我做了什麼**：新增 W5 課程頁，做側邊欄開關、Esc 關閉、提示文字更新，`aria-expanded` 跟著狀態改變（commit 10-07）。

**驗收**
- [x] 點 Menu 能開關 Sidebar，按 Esc 能關閉
- [x] 能用「Event → Function → DOM」說明一條互動鏈

**心得**：老師教我們先看程式結構，不要一開始就鑽語法。我用「使用者操作 → 事件 → listener → function → DOM 狀態 → 畫面」去拆側邊欄，比從第一行讀到最後容易找到入口。互動不只是視覺效果，按鈕的 `aria-expanded` 也要同步。這週也學到請 AI 改程式時要先描述「我要的互動」、要它說清楚改了哪裡、限制修改範圍，改完自己看 diff 再測一次原本的功能。

## W06：Fetch API / AJAX

**我做了什麼**：新增 W6 課程頁，用 `fetch()` 讀本機 JSON，可切換成 404 情境觀察錯誤處理；整理 HTTP status、CORS、Preflight、API Key 與 OAuth 的觀念（commit 10-20）。

**驗收**
- [x] `fetch()` 成功讀到 JSON 並顯示在畫面
- [x] 404 時有檢查 `response.ok` 並顯示錯誤訊息
- [ ] 串接外部公開 API（本週只用本機範例）

**心得**：我原本以為 `fetch()` 有回應就是成功，後來發現收到 404 時 Promise 還是會正常完成，所以一定要檢查 `response.ok`。失敗也要分清楚是 HTTP 錯誤、連線失敗、JSON 解析錯誤還是畫面 render 錯誤，各自要看不同的地方。CORS 和 API Key 讓我知道真正的秘密不能放在前端，因為瀏覽器拿得到的東西使用者都看得到。

## W07：Fetch API 串接與資料呈現

**我做了什麼**：首頁的導覽和摘要卡片共用 `GET /api/root`，點分類再呼叫 `GET /api/root/co/{cid}` 把明細顯示成表格；新增 W7 教材頁（commit 11-02）。

**驗收**
- [x] 摘要與明細兩支 API 都能在 Network 看到 200
- [x] 點分類後表格正確更新
- [ ] 串接外部公開 API（使用的是本機虛構資料）

**心得**：先載入摘要、需要時才取明細，這樣的安排讓我看到 API 回應的格式會直接影響前端怎麼做導覽和表格。收到資料後要先確認狀態成功、資料真的是陣列，空陣列和錯誤不能混成同一種畫面。除錯時我照順序看 Network 的網址和 status、JSON 欄位，再追事件有沒有呼叫對的 function，而不是只說「畫面沒出來」。

## W08：表單處理與前端輸入驗證

**我做了什麼**：做姓名、Email、密碼表單，用 `required`、`type="email"`、`minlength` 加上 JavaScript 檢查，每個欄位有自己的錯誤提示，輸入內容用 `textContent` 顯示（commit 11-02）。

**驗收**
- [x] 輸入錯誤時對應欄位顯示提示，並聚焦第一個錯誤欄位
- [x] 用 `textContent` 而不是 `innerHTML` 顯示使用者輸入

**心得**：前端驗證是讓使用者知道哪裡填錯，不是安全保證，因為使用者可以關掉 JavaScript 或直接呼叫 API，所以後端一定還要再驗一次。用 `textContent` 是為了避免使用者輸入的文字被當成 HTML 執行。這個表單只在瀏覽器檢查，不會送出或儲存資料，所以不能說已經完成註冊功能。

## W09：OAuth、使用者登入與 Token

**我做了什麼**：新增 OAuth/OIDC、Authentication 與 Authorization、Token/JWT、個資最小化的教材頁，加上瀏覽器端的登入狀態示範（使用假的固定字串，不連 Google、不送資料）（commit 11-06）。

**驗收**
- [x] 能說明 Authentication（你是誰）和 Authorization（你能做什麼）的差別
- [x] 示範頁不保存或傳送任何真實憑證
- [ ] 真正串接 Google 登入（資料庫課 Database-Systems 的 W06 有做後端 Google OIDC）

**心得**：OAuth、OIDC、Token、JWT 一開始全部混在一起。用校園比喻後比較清楚：進校門是確認身分，進成績資料室還要檢查權限。OAuth 處理授權，OIDC 補上確認身分；JWT 有簽章能防竄改，但內容沒有加密，所以不能放密碼或多餘的個資。畫面顯示「登入成功」不等於真的驗證了帳號，真正的檢查要在後端。

## W10：Session / Cookie 狀態管理

**我做了什麼**：用 AI 解釋 Cookie、Session、LocalStorage 的差別，討論老師的加分作業「sso.ncnu.edu.tw 之 cookie 探索」，這週只在聊天中學習，沒有 push 程式（11-25）。

**驗收**
- [x] 能說明 Cookie 會自動附帶在請求中，LocalStorage 不會
- [ ] 用 DevTools 查看 Cookie 的 HttpOnly、Secure、SameSite、Domain

**心得**：HTTP 本身不會記得我是誰，所以需要 Session 或 Token 維持登入。Cookie 會被瀏覽器自動帶給伺服器，這很方便，但也是 CSRF 能成功的原因，所以需要 SameSite 或 CSRF Token。HttpOnly 只是讓 JavaScript 讀不到，伺服器還是會收到。老師的「公用電腦登入安全」讓我知道無痕模式只是減少資料殘留，不能防止惡意程式；登出也應該讓後端的 Session 失效，不能只刪前端的 Cookie。

## W11：專案整合與重構

**我做了什麼**：目前 repo 裡還沒有這週的實作。

**驗收**（老師的最小 Checklist）
- [ ] 核心功能 ≥ 80%，主要 User Flow 可完整操作
- [ ] Frontend → API → DB 正常
- [x] `.env` 不在 GitHub（webui-lab 沒有使用 `.env`）
- [ ] 專案可以完整 Demo

**心得**：老師提醒接近期末時，重點不是叫 AI 繼續加功能，而是把現有專案完成、整理、安全化。AI 改完程式後我要能回答：改了哪個檔案、哪個 function、有沒有改 API、有沒有新增套件、Secret 放在哪、會不會影響原本功能。答不出來就不應該直接接受 AI 的修改。

## W12：部署前資安檢查清單

**我做了什麼**：目前 repo 裡還沒有這週的實作。

**驗收**
- [ ] 前端和 API 使用 HTTPS，沒有 Mixed Content
- [x] 前端沒有 Private Secret
- [ ] Production CORS 設定正確，沒有不必要的 `*`
- [ ] 公開 URL 可以正常操作

**心得**：部署不是把網站放上網就結束，公開之後 HTTPS、Secret、CORS 和權限控制都要再檢查一次。只保護前端是不夠的，因為 API 可以被直接呼叫。部署後也要開 DevTools 看 Console 有沒有錯誤、Network 有沒有不該出現的資料、Application 裡存了什麼。
