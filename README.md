# GramSetu — Gram Panchayat Complaint Portal

A full-stack website with citizen registration/login, complaint reporting and tracking, an admin dashboard, English/Kannada UI, light/dark theme, and optional Twilio SMS notifications.

## Put it online from GitHub (Render)

This repository includes `render.yaml`, so Render can read the deployment settings automatically.

1. Create a new **GitHub repository**. Keep it private unless you intentionally want the source code public.
2. Upload **all files and folders from this project** to the repository's top level. In particular, `render.yaml`, `package.json`, `server.js`, and `index.html` must be in the repository root (not inside an extra nested project folder).
3. Open [Render](https://render.com/) and sign in. Connect your GitHub account if asked.
4. In the Render dashboard, choose **New → Blueprint**, select your GramSetu repository, and continue.
5. Render reads `render.yaml`. When prompted, enter:
   - `ADMIN_PHONE`: the administrator's 10-digit Indian mobile number.
   - `ADMIN_PASSWORD`: a new strong password of at least 12 characters.
6. Create/deploy the Blueprint. After the first deploy finishes, open the `onrender.com` URL Render gives you.

The app uses a single Node web service for both the website and API. Do **not** deploy this as a GitHub Pages static site: GitHub Pages cannot run the Node backend required for login, admin access, complaint storage, and SMS.

## Make changes later

1. Edit the files in your GitHub repository (or edit them on your computer and push them with GitHub Desktop).
2. Commit/save the change to the branch connected to Render (usually `main`).
3. Render automatically builds and deploys the new commit. You do not need to upload the project to Render again.

For easy content and design changes, start with `index.html`. Backend/API changes belong in `server.js`. Deployment settings are in `render.yaml`.

## Local run (Windows)

1. Install Node.js 18 or newer.
2. Open this folder in File Explorer, click the address bar, type `cmd`, and press Enter.
3. Run:

   ```cmd
   copy .env.example .env
   notepad .env
   ```

4. In `.env`, set your own `ADMIN_PHONE` and `ADMIN_PASSWORD` (at least 12 characters). Save the file.
5. In the same Command Prompt window, run:

   ```cmd
   npm start
   ```

6. Open `http://localhost:3000`.

## SMS setup (optional)

SMS is disabled until Twilio is configured. In the Render service dashboard, open **Environment** and add these variables using credentials from your own Twilio account:

- `TWILIO_ACCOUNT_SID`
- `TWILIO_AUTH_TOKEN`
- `TWILIO_FROM` **or** `TWILIO_MESSAGING_SERVICE_SID`

Save the environment changes and redeploy. Keep all credentials in Render's Environment settings or your local `.env`; never put them in GitHub or in `index.html`.

## Important free-hosting limitation

The included Blueprint uses Render's **Free** web-service plan to make the first online demo easy. A free Render service has an ephemeral filesystem and can spin down after inactivity. This project currently stores accounts, complaints, uploaded photos, notification logs, and its session-signing key in files under `data/`. **Those records can be lost after a restart, spin-down, or redeploy on the Free plan.** Free web services cannot attach persistent disks.

This setup is suitable for trying the site or a college demonstration, not for real citizen records. For durable data, upgrade the Render web service to a paid plan and attach a persistent disk mounted at `/var/data`, then add `DATA_DIR=/var/data` in the service's Environment settings. The server supports `DATA_DIR` already. Back up any existing data before changing storage. For a real public service, use a managed database, secure photo storage, backups, and a security/privacy review.

## Project files

- `index.html` — website interface and browser-side behavior.
- `server.js` — Node.js API, authentication, complaint handling, and SMS integration.
- `package.json` — Node.js project commands.
- `render.yaml` — Render deployment configuration and automatic deploy settings.
- `.env.example` — local environment-variable template; copy to `.env` for local use.
- `.gitignore` — prevents local secrets and data files from being uploaded.

## Security reminders

- Never upload `.env`, Twilio credentials, passwords, or real citizen data to GitHub.
- Use a unique administrator password; do not reuse a personal password.
- This remains a project prototype and should not be used to collect real sensitive citizen information without further security work.
