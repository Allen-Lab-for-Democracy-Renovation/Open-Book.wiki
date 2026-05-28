# OpenBook Guide for IT Departments

This guide is for the person setting up OpenBook for their town. You should be comfortable with a command line. Setup takes a few hours.

OpenBook is a Node.js web app with a SQLite database (a single file — no database server needed). Your job is to get it running, point a web address at it, and hand the login to your town manager.

---

## Path A — Deploy with Vercel (Recommended)

Vercel is the simplest option. It handles builds, HTTPS, and hosting automatically. The free tier is sufficient for most towns.

### A1. Fork the repository

Go to [github.com/Allen-Lab-for-Democracy-Renovation/Open-Book](https://github.com/Allen-Lab-for-Democracy-Renovation/Open-Book) and click **Fork** to copy it to your town's GitHub account (or your own).

### A2. Connect to Vercel

1. Create a free account at [vercel.com](https://vercel.com)
2. Click **Add New Project** and import your forked repository
3. Vercel detects it as a Next.js project automatically
4. Click **Deploy**

That's it. Vercel builds the app and gives you a live URL like `openbook-abc123.vercel.app`. The database is created automatically during the build.

### A3. Set up your domain

Right now your portal is at a Vercel URL like `openbook-abc123.vercel.app`. This step connects a real address like `budget.yourtown.gov` so residents (and your town manager) see something recognizable. You need to do two things: tell Vercel what address to expect, and tell the internet where that address leads.

**First, add the domain in Vercel:**

In your Vercel project, go to **Settings → Domains → Add Domain**. Type the full address you want residents to use (e.g., `budget.yourtown.gov`) and click **Add**.

**Then, create a DNS record so the address points to Vercel:**

Go to wherever your town manages DNS records and add a new record:

| Field | What to enter |
|-------|---------------|
| **Type** | `CNAME` |
| **Name** (or Host) | Just the subdomain part — e.g., `budget` (not the full `budget.yourtown.gov`) |
| **Value** (or Points to) | `cname.vercel-dns.com` — this is the exact value to use, not a placeholder |

This record tells browsers that `budget.yourtown.gov` should be served by Vercel. Once the DNS record is live (usually a few minutes), Vercel detects it and issues an HTTPS certificate automatically — no action needed on your end for that part.

If your town doesn't manage its own DNS (e.g., CivicPlus or Granicus manages your website), ask your website vendor to create the CNAME record for you.

> **Tip:** Municipal governments can register `.gov` domains for free at [get.gov](https://get.gov).

### A4. Create the admin account

Go to `https://your-domain/admin/register`. Enter a name, email, and password. Click **Create Account**.

This page locks after the first account is created. Hand the login credentials to your town manager.

### A5. Applying updates

If you forked the repository, pull updates from the upstream repo and push to your fork — Vercel redeploys automatically.

> **Other cloud options:** [Railway](https://railway.app) and [Render](https://render.com) also work. Both require attaching a persistent volume for the database. Railway: mount at `/app/prisma`. Render: mount at `/opt/render/project/src/prisma`. Set the build command to `npm install && npm run build` and start command to `npm start`.

---

## Path B — Self-Hosted Server

Use this if your town has a Linux or Windows server that can run Node.js 20+.

### B1. Install Node.js

Install Node.js 20 LTS from [nodejs.org](https://nodejs.org). Verify with `node --version`.

### B2. Get the code

```bash
git clone https://github.com/Allen-Lab-for-Democracy-Renovation/Open-Book.git
cd Open-Book
```

### B3. Install and build

```bash
npm install
npm run build
```

The build step creates the database automatically. No `.env` file is needed — `DATABASE_URL` defaults to `file:./dev.db`.

### B4. Start the app

```bash
npm install -g pm2
pm2 start "npm start" --name openbook
pm2 save
pm2 startup
```

The app runs on port 3000. Verify at `http://your-server-ip:3000`.

### B5. Set up your domain

Create a subdomain like `budget.yourtown.gov`:

1. In your DNS provider, add an **A record** pointing to your server's IP
2. Set up a reverse proxy (nginx example below) to forward port 80/443 to port 3000
3. Use Certbot for a free SSL certificate

If your website is managed by CivicPlus or another vendor, ask them to create the DNS record for you.

> **Tip:** Municipal governments can register `.gov` domains for free at [get.gov](https://get.gov).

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

```bash
sudo certbot --nginx -d budget.yourtown.gov
```

### B6. Create the admin account

Go to `https://budget.yourtown.gov/admin/register`. Enter a name, email, and password. Click **Create Account**.

This page locks after the first account is created. Hand the login credentials to your town manager.

### B7. Applying updates

```bash
git pull origin main
npm install
npm run build
pm2 restart openbook
```

Database migrations run automatically during the build.

---

## After Setup

### Hand off to your town manager

Give them:
- The portal URL (e.g., `https://budget.yourtown.gov`)
- The admin login URL (`https://budget.yourtown.gov/admin/login`)
- The admin email and password

Point them to the **[Guide for Town Managers](Guide-for-Town-Managers)**. Your involvement from here is minimal — only needed if the server goes down or you need to pull code updates.

### Staff user management

If your town uses the capital request feature, the admin can invite department staff from the **Users** tab. Staff get a single-use invite link, click it, and create their account. The admin can also restrict invites to specific email domains (e.g., `yourtown.gov`) and generate password reset links.

### Backups

The database is one file: `dev.db`. Copy it to back up all your data:

```bash
cp dev.db dev.db.backup-$(date +%Y%m%d)
```

### Security

- Passwords hashed with scrypt, never stored in plaintext
- HTTP-only session cookies, 7-day expiry
- Staff registration requires a single-use admin-issued invite token
- No external services or third-party APIs — all data stays on your server

### Troubleshooting

**Database errors on startup:** Run `npx prisma migrate deploy` manually, then restart.

**Staff member can't log in:** Check the **Users** tab — create a new invite or click **Reset Password**.

**Transfer admin access:** Done from the admin panel's **Transfer** tab — no IT involvement needed.
