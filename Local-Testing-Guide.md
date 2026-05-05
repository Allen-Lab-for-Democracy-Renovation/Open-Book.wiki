# Local Testing Guide (Optional — For IT Departments)

This guide is for IT staff or developers who want to run OpenBook on their own computer before deploying it to a live server. This is useful for testing the software, exploring how it works, or reviewing updates before they go live.

**You do not need to do this to use OpenBook.** If you are ready to deploy to a live server, go directly to the [IT Department Guide](Guide-for-IT-Departments).

---

## What "Running Locally" Means

Running OpenBook locally means the app runs on your own laptop or desktop. It is only accessible from your computer — no one else can visit it. The web address will be `http://localhost:3000` instead of a real domain name.

This is useful for:
- Seeing how the app works before committing to a server
- Testing a code change before pushing it live
- Reviewing new updates from the OpenBook team before deploying them

---

## Prerequisites

Install both of these before starting:

**1. Node.js 18 or higher**
Download from [nodejs.org](https://nodejs.org). Choose the version labeled **LTS** (Long Term Support). Run the installer and accept all defaults.

To verify it installed correctly, open a terminal and type:
```bash
node --version
```
You should see a version number like `v20.x.x`.

**2. npm (comes with Node.js)**
Verify it is available:
```bash
npm --version
```
You should see a version number like `9.x.x` or higher.

---

## Step 1 — Download the Code

Go to the OpenBook GitHub page and click the green **Code** button, then **Download ZIP**. Save the ZIP file somewhere easy to find (like your Desktop) and unzip it.

Or, if you have `git` installed:
```bash
git clone https://github.com/Allen-Lab-for-Democracy-Renovation/Open-Book.git
```

---

## Step 2 — Open a Terminal in the Project Folder

**On Mac:**
Open the Terminal app (search for it with Cmd + Space). Then navigate into the project folder:
```bash
cd ~/Desktop/Open-Book
```
*(Adjust the path if you saved it somewhere else.)*

**On Windows:**
Open Command Prompt or PowerShell. Navigate into the project folder:
```
cd C:\Users\YourName\Desktop\Open-Book
```

---

## Step 3 — Install Dependencies

```bash
npm install
```

This downloads everything the app needs. It may take a minute or two. You will see a lot of text — that is normal.

---

## Step 4 — Create the Settings File

```bash
cp .env.example .env
```

On Windows:
```
copy .env.example .env
```

Open the `.env` file in any text editor (Notepad, TextEdit, VS Code) and make sure it contains:

```
DATABASE_URL="file:./prisma/dev.db"
SETUP_KEY="local-testing-key"
```

You can set `SETUP_KEY` to anything you want — it is used once to create your first admin account.

---

## Step 5 — Set Up the Database

```bash
npx prisma migrate dev
```

This creates the database file. You will see messages as each migration is applied. When it finishes with no errors, the database is ready.

---

## Step 6 — Start the App

```bash
npm run dev
```

After a few seconds you will see:
```
▲ Next.js 16.x.x (Turbopack)
  - Local: http://localhost:3000
✓ Ready in Xms
```

Open your browser and go to **http://localhost:3000**. You should see the OpenBook homepage.

---

## Step 7 — Create an Admin Account

Go to:
```
http://localhost:3000/admin/register
```

Enter a name, email, password, and the `SETUP_KEY` you set in Step 4 (`local-testing-key` if you used the example above).

Click **Register**. You are now logged in to the admin panel.

---

## Step 8 — Load Sample Data (Optional)

If you want to see the portal with realistic budget data already filled in, run:

```bash
npm run seed
```

This loads sample budget data from the `sample-data/` folder in the project. After seeding, go to `http://localhost:3000` and you will see a working portal with charts and tables populated.

---

## Stopping and Restarting the App

To stop the app, go back to your terminal and press **Ctrl + C**.

To start it again later, just run `npm run dev` again from the project folder. Your data will still be there — it is saved in the database file at `prisma/dev.db`.

---

## Pulling Updates

If the OpenBook team has released updates and you want to test them locally:

```bash
git pull origin main
npm install
npx prisma migrate dev
```

Then restart the app with `npm run dev`.

---

## Common Issues

**"Cannot find module" error on startup**
Run `npm install` again and retry.

**Database errors after pulling updates**
Run `npx prisma migrate dev` to apply new migrations. If errors persist, you can reset the database entirely (this deletes all local data):
```bash
npx prisma migrate reset
```
Then run `npm run seed` if you want sample data back.

**Port 3000 is already in use**
Another app is using that port. Either stop the other app, or run OpenBook on a different port:
```bash
npm run dev -- --port 3001
```
Then visit `http://localhost:3001`.

**Changes are not showing up**
The app uses hot reloading, so most changes appear automatically. If something seems stuck, stop the app (Ctrl + C) and run `npm run dev` again.
