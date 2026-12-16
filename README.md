# Iris Flower Classifier — report site

Static files for the interactive report. No server, no database, no build step needed to publish:
upload this folder as-is.

## Deploy to GitHub Pages

1. On github.com, click **+ → New repository**.
2. Name it `iris-flower-report`, set visibility **Public**, leave "Add a README file" unchecked,
   then **Create repository**.
3. On the empty repository page, click **"uploading an existing file"**.
4. Drag **every file and folder in this directory** in — `index.html`, `assets/`, `downloads/`,
   `favicon.svg`, `.nojekyll`.
5. Click **Commit changes**.
6. Go to **Settings → Pages**. Under **Build and deployment → Source**, choose **Deploy from a branch**,
   set **Branch** to `main` and **Folder** to `/ (root)`, then **Save**.
7. Wait about a minute. Your site is live at
   `https://littlepasluv.github.io/iris-flower-report/`.

## Deploy to Netlify (no repository needed)

1. Open https://app.netlify.com/drop
2. Drag this whole folder onto the page.
3. Netlify gives you a URL immediately, for example `https://random-name.netlify.app`.

## Rebuild after changing the report

From the project root:

```bash
bunx vite build --config vite.static.config.ts
```

The fresh files land in `site/`. Upload that folder again.

## Contents

- `index.html` — the page
- `assets/` — the compiled stylesheet and script
- `downloads/` — the executed notebook, README, requirements, and the submission ZIP
- `favicon.svg`, `.nojekyll`
