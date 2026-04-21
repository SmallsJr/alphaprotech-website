# AlphaProTech Website — Deployment Guide

This is a static website (HTML + CSS + JS). No build tools or servers required.

---

## File Structure

```
alphaprotech/
├── index.html          ← Main page
├── css/
│   └── style.css       ← All styles
├── js/
│   └── main.js         ← Animations, forms, nav
└── README.md           ← This file
```

---

## Step 1 — Set Up Formspree (Contact Forms)

Both forms use [Formspree](https://formspree.io) to receive submissions to your email. It's free for up to 50 submissions/month.

1. Go to https://formspree.io and create a free account.
2. Click **+ New Form** → name it "AlphaProTech Contact".
3. Copy the form endpoint URL (looks like `https://formspree.io/f/xyzabcde`).
4. Open `index.html` and replace both placeholder endpoints:

   - Line with `action="https://formspree.io/f/YOUR_FORM_ID"` (contact form) → replace with your contact form URL
   - Line with `action="https://formspree.io/f/YOUR_APPOINTMENT_FORM_ID"` (appointment form) → you can use the same URL, or create a second form in Formspree

5. Save the file.

You will now receive form submissions directly to the email you used to sign up for Formspree.

---

## Step 2 — Push to GitHub

You need [Git](https://git-scm.com/downloads) installed on your computer.

### First time setup (do once):
```bash
git config --global user.name "Your Name"
git config --global user.email "your@email.com"
```

### Create the repository:
1. Go to https://github.com and sign in.
2. Click **+** → **New repository**.
3. Name it `alphaprotech-website` (or whatever you prefer).
4. Set it to **Public** or **Private**.
5. Do NOT tick "Add README" — leave it empty.
6. Click **Create repository**.

### Push your files:
Open a terminal, navigate to your `alphaprotech` folder, then run:

```bash
# Initialise git in your project folder
git init

# Add all files
git add .

# First commit
git commit -m "Initial commit: AlphaProTech website"

# Connect to your GitHub repo (replace YOUR_USERNAME and REPO_NAME)
git remote add origin https://github.com/YOUR_USERNAME/alphaprotech-website.git

# Push to GitHub
git branch -M main
git push -u origin main
```

Your code is now on GitHub. ✅

---

## Step 3 — Deploy on Hostinger

### Option A: Upload directly via File Manager (simplest)

1. Log in to your Hostinger account at https://hpanel.hostinger.com
2. Go to **Hosting** → click **Manage** on your hosting plan.
3. Open **File Manager**.
4. Navigate to the `public_html` folder (this is your website root).
5. Upload all three items: `index.html`, `css/` folder, `js/` folder.
6. Your site is live at your domain! ✅

### Option B: Upload via FTP (using FileZilla)

1. Download [FileZilla](https://filezilla-project.org/) (free).
2. In Hostinger panel → **Hosting** → **Manage** → **FTP Accounts**.
3. Note your FTP credentials (host, username, password, port 21).
4. In FileZilla: File → Site Manager → New Site → enter credentials → Connect.
5. On the right panel, navigate to `public_html/`.
6. Drag and drop all files from the left panel (your local folder) to the right.
7. Done! ✅

### Option C: Connect GitHub to Hostinger (auto-deploy on push) — Recommended long-term

Hostinger supports Git deployment on Business and higher plans:

1. In Hostinger panel → **Hosting** → **Manage** → **Git**.
2. Click **Create** and connect your GitHub account.
3. Select the `alphaprotech-website` repository and the `main` branch.
4. Set the deploy path to `/public_html`.
5. Click **Deploy**.

After this is set up, every time you run `git push`, your site automatically updates. ✅

---

## Step 4 — Connect Your Domain

If you have a custom domain (e.g. alphaprotech.co.uk):

1. In Hostinger panel → **Domains** → click your domain.
2. Under **DNS / Nameservers**, point the nameservers to Hostinger's (if not already).
3. Under **Hosting** → **Manage** → **Domains**, assign your domain to your hosting.
4. Allow up to 24–48 hours for DNS propagation.

---

## Updating the Website Later

### Quick content edit (name, text, etc.):
- Edit `index.html` directly in any text editor (VSCode recommended).
- Save and re-upload (or push to GitHub if using Option C).

### Push an update to GitHub:
```bash
git add .
git commit -m "Update: describe what you changed"
git push
```

---

## Social Media Links

In `index.html`, find the social links section (search for `social-link linkedin`) and replace the `href="#"` with your actual profile URLs:

```html
<a href="https://linkedin.com/company/alphaprotech" ...>LinkedIn</a>
<a href="https://twitter.com/alphaprotech" ...>Twitter</a>
<a href="https://facebook.com/alphaprotech" ...>Facebook</a>
```

---

## Need Help?

If you get stuck at any step, just ask and provide the error message or screenshot.
