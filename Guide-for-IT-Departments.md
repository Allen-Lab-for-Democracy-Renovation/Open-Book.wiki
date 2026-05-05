# OpenBook Guide for IT Departments

This guide is for the person setting up and hosting OpenBook for their town. You should be comfortable with a command line, but you do not need to know how to write code. Setup takes a few hours the first time.

---

## Overview of What You Are Setting Up

OpenBook is a web application built with **Next.js** (a standard Node.js web framework). It stores data in a **SQLite database** (a single file on disk — no database server to manage). Your job is to:

1. Get the code running on a server
2. Set up the database
3. Point a web address at it
4. Create the first admin account
5. Hand the login to your finance staff

After that, finance staff manage everything through a browser-based admin panel. You should not need to be involved in day-to-day operations.

---

## Requirements

- **Node.js 18 or higher** (Node 20 LTS recommended) — [nodejs.org](https://nodejs.org)
- **npm 9 or higher** (comes bundled with Node.js)
- A server or hosting account that can run Node.js applications
- A domain name or subdomain pointed at your server

---

## Step 1 — Choose a Hosting Approach

Pick whichever of these matches your situation.

### Option A: Use Your Town's Existing Server Infrastructure

If your town already has a Linux or Windows Server that you manage, and it can run Node.js 18+, you can host OpenBook there.

- On **Linux (Ubuntu/Debian):** Install Node.js using `nvm` or the official NodeSource package. Use `pm2` to keep the app running as a background process.
- On **Windows Server:** Install Node.js from [nodejs.org](https://nodejs.org). Use **PM2 for Windows** or **NSSM** to run it as a Windows service.
- Use your existing reverse proxy (nginx, IIS, Apache) to forward traffic from port 80/443 to the app (which runs on port 3000 by default).

> **Note:** If your town's main website runs on a managed platform like CivicPlus or Granicus, you cannot add OpenBook as a subfolder of that site. Host it separately and use a subdomain (e.g., `budget.yourtown.gov`) pointed at your server.

### Option B: Railway (Recommended for Simplicity)

[Railway](https://railway.app) is a cloud hosting platform that runs Node.js apps with minimal configuration. It has a SOC 2 Type I certification and is appropriate for this use case. Cost is approximately $5–$20/month.

### Option C: Render

[Render](https://render.com) is similar to Railway and has a SOC 2 Type II certification. Also approximately $7–$25/month.

The remaining steps in this guide cover all three options, with notes for each where they differ.

---

## Step 2 — Get the Code

### If hosting on your own server:

Download or clone the repository to your server:

```bash
git clone https://github.com/Allen-Lab-for-Democracy-Renovation/Open-Book.git
cd Open-Book
```

If you do not have `git` installed, you can download a ZIP from the GitHub page (click the green **Code** button → **Download ZIP**), upload it to your server, and unzip it.

### If using Railway or Render:

You will connect these services directly to the GitHub repository. You do not need to download anything yourself. Skip to Step 4.

---

## Step 3 — Install Dependencies (Own Server Only)

In your project folder, run:

```bash
npm install
```

This downloads all the packages OpenBook needs. It may take a minute or two.

---

## Step 4 — Create the Environment File

OpenBook needs two configuration values: a database location and a secret setup key. These are stored in a file called `.env`.

### On your own server:

```bash
cp .env.example .env
```

Open `.env` in a text editor and set it to:

```
DATABASE_URL="file:./prisma/dev.db"
SETUP_KEY="choose-any-secret-string-here"
```

- `DATABASE_URL` tells OpenBook where to store its database file. Use the path above exactly.
- `SETUP_KEY` is a password you create right now. It is used exactly once — when you create the first admin account. After that it is not needed for day-to-day use. **Write it down and share it securely with your finance staff so they can register.**

### On Railway or Render:

You will enter these as **environment variables** in the hosting platform's dashboard (no `.env` file needed). In both platforms, look for a "Variables" or "Environment" section in your project settings and add:

| Variable | Value |
|---|---|
| `DATABASE_URL` | `file:./prisma/dev.db` |
| `SETUP_KEY` | your chosen secret string |

---

## Step 5 — Set Up Persistent Storage (Railway and Render Only)

This is a critical step. OpenBook's database is a single file on disk. Cloud platforms like Railway and Render can restart your app at any time, which would delete any files that aren't on a **persistent volume** (permanent disk storage).

### On Railway:

1. In your Railway project, click **New** → **Volume**
2. Set the mount path to `/app/prisma`
3. Give it a name like `openbook-data`
4. Click **Create**

This tells Railway to keep the `prisma/` folder — where the database lives — permanently, even across restarts.

### On Render:

1. In your Render service, go to **Disks** in the left sidebar
2. Click **Add Disk**
3. Set the mount path to `/opt/render/project/src/prisma`
4. Set a size (1 GB is more than enough)
5. Save

---

## Step 6 — Set Up the Database

OpenBook uses a tool called Prisma to set up its database. This creates the database file and all the tables OpenBook needs. You only do this once.

### On your own server:

```bash
npx prisma migrate dev
```

You will see a series of messages as the database is created. When it finishes without errors, the database is ready.

If you ever pull new code updates from GitHub and see database errors after restarting, run:

```bash
npx prisma migrate dev
```

again to apply any new changes.

### On Railway or Render:

Add a **build command** or **pre-deploy command** in your platform's settings:

```bash
npm install && npx prisma migrate dev --name init && npm run build
```

This runs automatically each time you deploy. On Railway, this goes in **Settings → Build Command**. On Render, this goes in **Build Command** in your service configuration.

---

## Step 7 — Start the Application

### On your own server (development/testing):

```bash
npm run dev
```

This starts the app on port 3000. Visit `http://your-server-ip:3000` to confirm it is working.

### On your own server (production):

For a production server, build and start the optimized version:

```bash
npm run build
npm start
```

To keep it running permanently, use `pm2`:

```bash
npm install -g pm2
pm2 start "npm start" --name openbook
pm2 save
pm2 startup
```

### On Railway or Render:

The platform starts the app automatically after each deploy. Railway uses the `start` script from `package.json` by default. Render should be configured with:
- **Build Command:** `npm install && npx prisma migrate dev --name init && npm run build`
- **Start Command:** `npm start`

---

## Step 8 — Set Up the Domain or Subdomain

You want residents to reach the portal at a real web address, not a raw IP or a platform-generated URL.

**Recommended approach:** Create a subdomain on your town's existing domain, such as `budget.yourtown.gov`. This is a DNS change — it does not involve your CivicPlus or other website vendor.

### To create the subdomain:

1. Log into wherever your town manages its DNS records (usually your domain registrar, or your IT vendor if they manage DNS for you).
2. Add a new **CNAME record**:
   - **Name/Host:** `budget` (or whatever subdomain you want)
   - **Points to / Value:** the address provided by your hosting platform
     - Railway gives you a URL like `openbook-production.up.railway.app`
     - Render gives you a URL like `openbook.onrender.com`
     - For your own server: create an **A record** pointing to your server's IP address
3. Save the record. DNS changes can take 10–60 minutes to propagate.

### On Railway or Render:

After setting up DNS, add your custom domain in the platform:
- **Railway:** Settings → Domains → Custom Domain → enter your subdomain
- **Render:** Settings → Custom Domains → Add Custom Domain

Both platforms will provide an SSL certificate automatically (HTTPS). No additional configuration needed.

### On your own server:

Set up a reverse proxy to forward requests to port 3000. With **nginx**, a minimal configuration looks like:

```nginx
server {
    listen 80;
    server_name budget.yourtown.gov;
    location / {
        proxy_pass http://localhost:3000;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection 'upgrade';
        proxy_set_header Host $host;
    }
}
```

For HTTPS, use **Certbot** (free) to get an SSL certificate:

```bash
sudo certbot --nginx -d budget.yourtown.gov
```

---

## Step 9 — Create the First Admin Account

Once the app is running and the domain is live, go to:

```
https://budget.yourtown.gov/admin/register
```

Fill in:
- A name for the admin account (e.g., "Finance Department")
- An email address for the account
- A password (at least 8 characters)
- The `SETUP_KEY` you created in Step 4

Click **Register**. The admin account is now created. You will be redirected to the login page.

> **This is the only time `SETUP_KEY` is used.** After the first account is created, it is not needed for logging in — only email and password are used going forward.

---

## Step 10 — Hand Off to Finance Staff

Give your finance staff:
- The URL for the public portal: `https://budget.yourtown.gov`
- The URL for the admin panel: `https://budget.yourtown.gov/admin/login`
- The email and password for the admin account

Point them to the **Finance Staff Guide** in this wiki. Your involvement from this point forward should be minimal — only needed if the app stops running or you need to apply code updates.

---

## Applying Code Updates

When the OpenBook team releases updates, here is how to apply them:

### On your own server:

```bash
git pull origin main
npm install
npx prisma migrate dev
npm run build
pm2 restart openbook
```

### On Railway or Render:

If you connected the service to the GitHub repository directly, updates deploy automatically when the repository is updated. Otherwise, trigger a manual redeploy from the platform dashboard.

---

## Troubleshooting

**The app crashes on startup with a database error:**
Run `npx prisma migrate dev` and restart. This usually means a new migration needs to be applied.

**"0 rows after uploading" in the admin panel:**
This is a data issue, not a hosting issue. Point your finance staff to the upload troubleshooting section of their guide.

**The site is slow or timing out:**
Check that your persistent volume is mounted correctly and the database file exists at `prisma/dev.db`. A missing database causes the app to fail silently on some platforms.

**Forgot the SETUP_KEY:**
Check the `.env` file on your server, or the environment variables in your Railway/Render dashboard.

**Need to transfer admin access to a new person:**
The finance staff can do this themselves from the admin panel under the **Transfer** tab — no IT involvement needed.
