# ⚖ Justice Junction 24/7 — Complete Setup & Deployment Guide

---

## PART 1 — INSTALL REQUIRED SOFTWARE
*(Do this first, only once on your computer)*

---

### 1.1 Install Node.js
1. Go to 👉 https://nodejs.org
2. Download **LTS version** (green button)
3. Run the installer — click Next → Next → Install
4. To verify, open Command Prompt and type:
   ```
   node --version
   ```
   You should see something like: `v20.11.0`

---

### 1.2 Install VS Code (if not already)
1. Go to 👉 https://code.visualstudio.com
2. Download and install it
3. Open VS Code

---

### 1.3 Install Git
1. Go to 👉 https://git-scm.com/download/win
2. Download and install (click Next for everything)
4. Verify in Command Prompt:
   ```
   git --version
   ```

---

## PART 2 — SET UP THE PROJECT IN VS CODE

---

### 2.1 Extract & Open the Project
1. Download the `justice-junction.zip` file from Claude
2. Right click → **Extract All** → choose a folder (e.g. Desktop)
3. Open VS Code
4. Click **File → Open Folder**
5. Select the `justice-junction` folder
6. Click **Select Folder**

---

### 2.2 Open the Terminal in VS Code
- Press `` Ctrl + ` `` (backtick key, top-left of keyboard)
- OR go to **Terminal → New Terminal**
- A terminal panel will open at the bottom

---

### 2.3 Install Project Dependencies
In the VS Code terminal, type:
```bash
npm install
```
Wait for it to finish. You will see a `node_modules` folder appear.

---

### 2.4 Install Netlify CLI (Global Tool)
```bash
npm install -g netlify-cli
```
Verify it worked:
```bash
netlify --version
```

---

## PART 3 — SET UP MONGODB ATLAS (FREE DATABASE)

---

### 3.1 Get Your Connection String
1. Go to 👉 https://cloud.mongodb.com
2. You already have **Cluster0** — good!
3. Click the green **"Get connection string"** button
4. Select **"Drivers"**
5. Driver: **Node.js** | Version: latest
6. Copy the connection string — looks like:
   ```
   mongodb+srv://ayush:<password>@cluster0.xxxxx.mongodb.net/
   ```
7. Replace `<password>` with your actual password
8. Add the database name before the `?`:
   ```
   mongodb+srv://ayush:YOUR_PASSWORD@cluster0.xxxxx.mongodb.net/justicejunction?retryWrites=true&w=majority
   ```

---

### 3.2 Allow All IP Access (Very Important!)
Without this step, your app CANNOT connect to the database.

1. In MongoDB Atlas left sidebar → **Security → Network Access**
2. Click **"Add IP Address"**
3. Click **"Allow Access from Anywhere"**
4. It will fill in `0.0.0.0/0` automatically
5. Click **Confirm**
6. Wait 1–2 minutes for it to activate

---

## PART 4 — CREATE YOUR .env FILE

---

### 4.1 Create the File
1. In VS Code, look at the file explorer on the left
2. Click the **New File** icon (or right-click → New File)
3. Name it exactly: `.env` (with the dot at the start)
4. Paste this inside:

```env
MONGODB_URI=mongodb+srv://ayush:YOUR_PASSWORD@cluster0.xxxxx.mongodb.net/justicejunction?retryWrites=true&w=majority
JWT_SECRET=justicejunction_super_secret_2025
NODE_ENV=development
```

⚠️ Replace `YOUR_PASSWORD` with your actual MongoDB password
⚠️ Replace `cluster0.xxxxx` with your actual cluster address from step 3.1

---

## PART 5 — RUN THE PROJECT LOCALLY

---

### 5.1 Start the Development Server
In the VS Code terminal:
```bash
netlify dev
```

You will see output like:
```
◈ Netlify Dev ◈
◈ Server listening on port 8888
```

### 5.2 Open in Browser
Go to 👉 **http://localhost:8888**

Your Justice Junction website is now running locally! ✅

---

### 5.3 Load Demo Lawyers (First Time Only)
Open your browser and go to:
```
http://localhost:8888/api/lawyers/seed/demo
```
Use Postman or run this in your browser Console (F12 → Console tab):
```javascript
fetch('/api/lawyers/seed/demo', {method:'POST'}).then(r=>r.json()).then(console.log)
```
You should see: `{ message: 'Demo lawyers seeded', count: 6 }`

Now go to the search page — lawyers will appear! ✅

---

### 5.4 Test the Full Flow Locally
1. Open http://localhost:8888
2. Click **Register Free**
3. Register as a **Client** — fill name, email, password
4. Go to **Find Lawyers** — search by city
5. Click **Book Now** on any lawyer
6. Fill booking form and confirm
7. Go to **Dashboard** — see your booking
8. Logout → Register again as a **Lawyer**
9. In Lawyer Dashboard → post a case update
10. Login as client again → see the update ✅

---

## PART 6 — DEPLOY TO NETLIFY (FREE LIVE HOSTING)

---

### 6.1 Create a Free Netlify Account
1. Go to 👉 https://netlify.com
2. Click **Sign Up**
3. Sign up with your **GitHub** or **Email**

---

### 6.2 Create a GitHub Repository
*(Netlify deploys from GitHub)*

1. Go to 👉 https://github.com and create a free account
2. Click **New Repository** (green button or + icon)
3. Name it: `justice-junction`
4. Set to **Public**
5. Click **Create Repository**
6. Copy the repository URL (e.g. `https://github.com/ayush/justice-junction.git`)

---

### 6.3 Push Your Code to GitHub
In VS Code terminal:
```bash
git init
git add .
git commit -m "Justice Junction 24/7 - Initial commit"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/justice-junction.git
git push -u origin main
```
Replace `YOUR_USERNAME` with your GitHub username.

When prompted, enter your GitHub username and password.

---

### 6.4 Connect GitHub to Netlify
1. Go to 👉 https://app.netlify.com
2. Click **"Add new site"** → **"Import an existing project"**
3. Click **"Deploy with GitHub"**
4. Authorize Netlify to access your GitHub
5. Search and select **justice-junction** repository
6. Configure build settings:
   - **Branch to deploy:** `main`
   - **Publish directory:** `public`
   - **Functions directory:** `netlify/functions`
7. Click **Deploy site**

Netlify will give you a live URL like:
`https://amazing-name-123456.netlify.app`

---

### 6.5 Add Environment Variables on Netlify
⚠️ THIS STEP IS CRITICAL — without this, your live site has no database

1. In Netlify dashboard → click your site
2. Go to **Site configuration → Environment variables**
3. Click **"Add a variable"** and add:

| Key | Value |
|-----|-------|
| `MONGODB_URI` | your full mongodb+srv://... string |
| `JWT_SECRET` | `justicejunction_super_secret_2025` |
| `NODE_ENV` | `production` |

4. Click **Save**
5. Go to **Deploys → Trigger deploy → Deploy site**

---

### 6.6 Seed Demo Lawyers on Live Site
After deployment, open browser console on your live site (F12):
```javascript
fetch('/api/lawyers/seed/demo', {method:'POST'}).then(r=>r.json()).then(console.log)
```

---

### 6.7 Your Site is LIVE! 🎉
Share your Netlify URL with anyone:
```
https://your-site-name.netlify.app
```

---

## PART 7 — CUSTOM DOMAIN (Optional)

---

### 7.1 Get a Free Domain (Freenom)
1. Go to 👉 https://freenom.com
2. Search for `justicejunction` → get `.tk` or `.ml` free domain

### 7.2 Connect to Netlify
1. Netlify dashboard → **Domain management → Add domain**
2. Enter your domain name
3. Follow Netlify's DNS instructions

---

## TROUBLESHOOTING

---

### ❌ "Cannot connect to MongoDB"
✅ Fix: Go to MongoDB Atlas → Network Access → Add `0.0.0.0/0`

### ❌ "Module not found" error
✅ Fix: Run `npm install` again in the terminal

### ❌ "netlify is not recognized"
✅ Fix: Run `npm install -g netlify-cli` then close and reopen terminal

### ❌ No lawyers showing on search page
✅ Fix: Run the seed command in browser console:
```javascript
fetch('/api/lawyers/seed/demo',{method:'POST'}).then(r=>r.json()).then(console.log)
```

### ❌ Login not working on live site
✅ Fix: Check that `MONGODB_URI` and `JWT_SECRET` are set in Netlify environment variables

### ❌ Functions returning 404 on Netlify
✅ Fix: Make sure `netlify.toml` exists with correct redirect rules (already included)

---

## QUICK REFERENCE COMMANDS

```bash
# Install dependencies
npm install

# Run locally
netlify dev

# Login to Netlify
netlify login

# Deploy to Netlify
netlify deploy --prod

# Push updates to GitHub (auto-deploys to Netlify)
git add .
git commit -m "update"
git push
```

---

## PAGES & THEIR URLS

| Page | Local URL | Description |
|------|-----------|-------------|
| Homepage | http://localhost:8888 | Main landing page |
| Search | http://localhost:8888/pages/search.html | Find lawyers |
| Login | http://localhost:8888/pages/login.html | Login / Register |
| Book | http://localhost:8888/pages/book.html | Book a lawyer |
| Dashboard | http://localhost:8888/pages/dashboard.html | Client & Lawyer panel |

---

Built for Justice Junction 24/7 ⚖
