# Publishing this site on GitHub Pages

This folder is a complete static website — no build step, no framework required.

Files:
- `index.html` — the page
- `styles.css` — the styling
- `profile.jpg` — your portrait photo (web-optimized)
- `.nojekyll` — tells GitHub Pages to serve the files directly (skip Jekyll)
- `DEPLOY.md` — these instructions

## Option 1 — Personal site (recommended)

Publishes at **https://steven-m-dot.github.io**

1. Go to https://github.com/new
2. **Repository name:** `steven-m-dot.github.io` (must match exactly)
3. Set visibility to **Public**
4. Click **Create repository**
5. On the new repo page, click **Add file → Upload files**
6. Upload `index.html`, `styles.css`, `profile.jpg` and `.nojekyll` (the `.nojekyll` file may be hidden — you can also create it later via **Add file → Create new file**, name it `.nojekyll`, leave it empty, and commit)
7. Click **Commit changes**
8. Go to **Settings → Pages**
9. Under **Build and deployment → Source**, choose **Deploy from a branch**
10. Set **Branch** to `main` and folder to `/ (root)`, then click **Save**
11. Wait 1–3 minutes, then open **https://steven-m-dot.github.io**

## Option 2 — Project site

Publishes at **https://steven-m-dot.github.io/REPO-NAME/**

Use this if you want to keep the site inside an existing repository (e.g. `steven-m-dot`):
1. Put `index.html`, `styles.css` and `.nojekyll` in the repo root (or in a `/docs` folder).
2. Go to **Settings → Pages**.
3. Source: **Deploy from a branch** → branch `main` → folder `/ (root)` (or `/docs`).
4. Save and wait for the published link.

## Updating the site

Edit `index.html` (text) or `styles.css` (colors/layout), then upload the changed file again or edit it directly on GitHub. The live site updates automatically after the commit.

## Optional: custom domain

Buy a domain (e.g. `stevenmatchaya.com`), then in **Settings → Pages → Custom domain** enter it and follow GitHub's DNS instructions. GitHub will create a `CNAME` file in the repo.

## Security

Do not put passwords, API keys, private datasets or personal phone numbers in this site — everything in a public repository is visible and can be copied.
