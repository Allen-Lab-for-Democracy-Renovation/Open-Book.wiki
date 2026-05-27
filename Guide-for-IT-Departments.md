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

### Option B: Vercel (Recommended for Simplicity)

[Vercel](https://vercel.com) is the company behind Next.js and the most straightforward option for deploying OpenBook. It handles builds, HTTPS, and scaling automatically. Their free tier is sufficient for most towns; paid plans start at $20/month if you outgrow it.

### Option C: Railway

[Railway](https://railway.app) is a cloud hosting platform that runs Node.js apps with minimal configuration. It has a SOC 2 Type I certification and is appropriate for this use case. Cost is approximately $5–$20/month.

### Option D: Render

[Render](https://render.com) is similar to Railway and has a SOC 2 Type II certification. Also approximately $7–$25/month.

The remaining steps in this guide cover all options, with notes for each where they differ.

---

## Step 2 — Get the Code

### If hosting on your own server:

Download or clone the repository to your server:

```bash
git clone https://github.com/Allen-Lab-for-Democracy-Renovation/Open-Book.git
cd Open-Book
```

If you do not have `git` installed, you can download a ZIP from the GitHub page (click the green **Code** button → **Download ZIP**), upload it to your server, and unzip it.

### If using Vercel, Railway, or Render:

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

OpenBook needs one configuration value: the database location. This is stored in a file called `.env`.

### On your own server:

```bash
cp .env.example .env
```

The `.env.example` file already contains the correct default:

```
DATABASE_URL="file:./dev.db"
```

This tells OpenBook where to store its database file. You should not need to change this.

### On Vercel, Railway, or Render:

You will enter this as an **environment variable** in the hosting platform's dashboard (no `.env` file needed). In your platform's settings, look for a "Variables" or "Environment" section and add:

| Variable | Value |
|---|---|
| `DATABASE_URL` | `file:./dev.db` |

---

## Step 5 — Set Up Persistent Storage (Cloud Platforms Only)

This is a critical step for cloud hosting. OpenBook's database is a single file on disk. Cloud platforms can restart your app at any time, which would delete any files that aren't on **persistent storage**.

### On Vercel:

Vercel's serverless architecture handles this differently. For production use with Vercel, consider using a hosted SQLite service like Turso or LiteFS, or keep the SQLite file on a persistent volume. Contact the OpenBook team for specific Vercel configuration guidance.

### On Railway:

1. In your Railway project, click **New** → **Volume**
2. Set the mount path to `/app/prisma`
3. Give it a name like `openbook-data`
4. Click **Create**

This tells Railway to keep the database folder permanently, even across restarts.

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

The database is set up automatically when you start the app (the `dev` and `build` scripts run migrations first). But you can also run it manually:

```bash
npx prisma migrate deploy
```

You will see a series of messages as the database is created. When it finishes without errors, the database is ready.

### On cloud platforms (Vercel, Railway, Render):

Add a **build command** in your platform's settings:

```bash
npm install && npm run build
```

The build script automatically runs `prisma migrate deploy` before building, so the database is created on every deploy. On Railway, this goes in **Settings → Build Command**. On Render, this goes in **Build Command** in your service configuration.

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

### On Vercel:

The platform builds and starts the app automatically after each deploy. Vercel detects Next.js projects and configures everything. No manual start command needed.

### On Railway or Render:

The platform starts the app automatically after each deploy. Configure:
- **Build Command:** `npm install && npm run build`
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
     - Vercel gives you a URL like `openbook.vercel.app`
     - Railway gives you a URL like `openbook-production.up.railway.app`
     - Render gives you a URL like `openbook.onrender.com`
     - For your own server: create an **A record** pointing to your server's IP address
3. Save the record. DNS changes can take 10–60 minutes to propagate.

### On cloud platforms:

After setting up DNS, add your custom domain in the platform:
- **Vercel:** Settings → Domains → Add Domain → enter your subdomain
- **Railway:** Settings → Domains → Custom Domain → enter your subdomain
- **Render:** Settings → Custom Domains → Add Custom Domain

All platforms will provide an SSL certificate automatically (HTTPS). No additional configuration needed.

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
- A **name** for the admin account (e.g., "Finance Department")
- An **email address** for the account
- A **password** (at least 8 characters)

Click **Create Account**. The admin account is now created and you will be logged into the admin panel.

> **This registration page is only available when no admin account exists yet.** Once the first admin is created, this page is locked. Additional admin access is managed through the **Transfer** tab in the admin panel.

---

## Step 10 — Set Up Staff User Management (Optional)

If your town plans to use the staff portal for capital expenditure requests, the admin can invite staff members from the **Users** tab in the admin panel.

### How staff invites work:

1. The admin goes to the **Users** tab
2. Enters the staff member's email address and clicks **Create Invite**
3. A unique invite link is generated and copied to the clipboard
4. The admin sends that link to the staff member (via email, text, or in person)
5. The staff member opens the link, fills in their name, department, and password, and their account is created

Staff cannot self-register — every account must be created through an admin invite.

### Email domain restrictions (optional):

The admin can restrict which email domains are allowed for staff accounts. For example, setting `yourtown.gov` means only email addresses ending in `@yourtown.gov` can be invited. This is configured in the **Users** tab under **Allowed Email Domains**.

### Password resets:

If a staff member forgets their password, the admin can generate a one-time password reset link from the **Users** tab by clicking **Reset Password** next to the staff member's name.

---

## Step 11 — Hand Off to Finance Staff

Give your finance staff:
- The URL for the public portal: `https://budget.yourtown.gov`
- The URL for the admin panel: `https://budget.yourtown.gov/admin/login`
- The email and password for the admin account

Point them to the **[Finance Staff Guide](Guide-for-Finance-Staff)** in this wiki. Your involvement from this point forward should be minimal — only needed if the app stops running or you need to apply code updates.

---

## Applying Code Updates

When the OpenBook team releases updates, here is how to apply them:

### On your own server:

```bash
git pull origin main
npm install
npm run build
pm2 restart openbook
```

The build command automatically runs database migrations, so any new database changes are applied during the build step.

### On Vercel:

If you connected Vercel to the GitHub repository directly, updates deploy automatically when the repository is updated. Otherwise, trigger a manual redeploy from the Vercel dashboard.

### On Railway or Render:

If you connected the service to the GitHub repository directly, updates deploy automatically when the repository is updated. Otherwise, trigger a manual redeploy from the platform dashboard.

---

## Security Notes

- **Passwords** are hashed using scrypt (a modern, secure algorithm). Plain-text passwords are never stored.
- **Sessions** use HTTP-only cookies that expire after 7 days. Users are automatically logged out after that.
- **SQLite database** is a single file on disk. Back it up regularly by copying the `dev.db` file.
- **Staff invites** use single-use UUID tokens. Each invite link works only once and is tied to a specific email address.
- **No external services required.** OpenBook does not call any third-party APIs. All data stays on your server.

---

## Backups

The entire database is stored in a single file: `dev.db` in the project root (or the path specified in `DATABASE_URL`). To back up your data:

```bash
cp dev.db dev.db.backup-$(date +%Y%m%d)
```

Schedule this as a cron job for automatic daily backups. On cloud platforms, check your provider's backup and snapshot options.

---

## Troubleshooting

**The app crashes on startup with a database error:**
The `npm run build` and `npm run dev` commands automatically run `prisma migrate deploy`. If you see database errors, try running it manually: `npx prisma migrate deploy` and then restart.

**"0 rows after uploading" in the admin panel:**
This is a data issue, not a hosting issue. Point your finance staff to the upload troubleshooting section of their guide.

**The site is slow or timing out:**
Check that your persistent volume is mounted correctly and the database file exists at `dev.db`. A missing database causes the app to fail silently on some platforms.

**Staff member cannot log in:**
Check the **Users** tab in the admin panel. If their account shows as unverified, the invite may not have been completed. Create a new invite for them. If they forgot their password, use the **Reset Password** button.

**Need to transfer admin access to a new person:**
The finance staff can do this themselves from the admin panel under the **Transfer** tab — no IT involvement needed.
