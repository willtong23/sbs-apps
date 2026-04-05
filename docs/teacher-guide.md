# Teacher Guide: Sharing Your Gemini Canvas App
# 教師指南：分享你的 Gemini Canvas 應用程式

---

## Workflow A: Send to Will (Recommended)
## 方法 A：傳送給 Will（推薦）

### Step 1: Copy your app code 複製你的應用程式碼

1. Open your finished app in Gemini Canvas
   打開 Gemini Canvas 中完成的應用程式

2. Click the **code view** button (looks like `</>`) to see the HTML code
   按 **程式碼檢視** 按鈕（看起來像 `</>`）查看 HTML 代碼

3. Select all the code (`Cmd+A` on Mac) and copy it (`Cmd+C`)
   全選代碼（Mac 用 `Cmd+A`）然後複製（`Cmd+C`）

### Step 2: Send to Will 傳送給 Will

4. Paste the code into a message to Will — Slack, email, or WhatsApp all work
   把代碼貼到給 Will 的訊息中——Slack、電郵或 WhatsApp 都可以

5. Include:
   請附上：
   - **App name** 應用程式名稱 (e.g. "Y5 Fractions Quiz")
   - **Which year group** 適用年級 (e.g. Y4, Y5, Y6)
   - **One-line description** 一行簡介

6. Will deploys it and sends you the link (usually within a few minutes)
   Will 會部署並傳回連結（通常幾分鐘內完成）

### Step 3: Share with parents 分享給家長

7. You'll receive a link like: `https://sbs-apps.vercel.app/apps/fractions-quiz/`
   你會收到類似這樣的連結

8. Share this link in your class group / newsletter
   在班群或通訊中分享這個連結

9. Parents open it on their phone — no app download needed
   家長在手機上直接打開——不需要下載任何程式

---

## Workflow B: Self-serve via GitHub (Advanced)
## 方法 B：自助透過 GitHub（進階）

> Will will run a training session before you try this.
> Will 會先做培訓再讓你嘗試。

### Step 1: Open the repo on GitHub 打開 GitHub 上的專案

1. Go to the school-apps repository on GitHub
   前往 GitHub 上的 school-apps 儲存庫

2. Navigate to the `apps/` folder
   進入 `apps/` 資料夾

### Step 2: Create a new folder 建立新資料夾

3. Click **Add file** → **Create new file**
   點擊 **Add file** → **Create new file**

4. Type your folder name followed by `/index.html`
   輸入你的資料夾名稱加上 `/index.html`
   - Example 範例: `apps/times-tables-quiz/index.html`
   - Use lowercase, hyphens, no spaces 用小寫英文、連字號、不要空格

### Step 3: Paste your code 貼上你的代碼

5. Paste your Gemini Canvas HTML into the editor
   把 Gemini Canvas 的 HTML 貼到編輯器中

6. Scroll down, type a short description (e.g. "Add times tables quiz")
   往下捲，輸入簡短描述

7. Click **Commit changes**
   按 **Commit changes**

8. The app deploys automatically in about 30 seconds
   應用程式約 30 秒後自動部署

---

## Tips 小貼士

- **Test on your phone** before sharing with parents
  分享給家長前，先在自己手機上測試

- **Keep it simple** — one HTML file per app works best
  保持簡單——每個應用程式一個 HTML 檔案最好

- If Gemini gives you **React** code (you'll see `import React`), ask Gemini to "rewrite this as plain HTML without React"
  如果 Gemini 給你 **React** 代碼（你會看到 `import React`），請 Gemini「用純 HTML 重寫，不要 React」

- All apps are **public** — don't include student names or private information
  所有應用程式都是**公開的**——不要包含學生姓名或私人資料
