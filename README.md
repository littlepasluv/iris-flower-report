# Iris Flower Classifier — report site

Static files for the interactive reports. No server, no database, no build step needed to publish:
upload this folder as-is.

## Deploy to GitHub Pages

1. On github.com, click **+ → New repository**.
2. Name it `iris-flower-report`, set visibility **Public**, leave "Add a README file" unchecked,
   then **Create repository**.
3. On the empty repository page, click **"uploading an existing file"**.
4. Drag **every file and folder in this directory** in — `index.html`, `spam.html`, `digits.html`,
   `movies.html`, `deploy.html`, `assets/`, `downloads/`, `favicon.svg`.
5. Click **Commit changes**.
6. Go to **Settings → Pages**. Under **Build and deployment → Source**, choose **Deploy from a branch**,
   set **Branch** to `main` and **Folder** to `/ (root)`, then **Save**.
7. Wait about a minute. Your site is live at
   `https://littlepasluv.github.io/iris-flower-report/`.

## Update an existing GitHub Pages repository

Upload the new files over the existing ones in `iris-flower-report`, including the complete `assets/`
and `downloads/` folders. Commit the changes; GitHub Pages rebuilds automatically. The new deployment report
is `https://littlepasluv.github.io/iris-flower-report/deploy.html`.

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

- `index.html` — the Iris report (Task 1)
- `spam.html` — the spam detector report (Task 2)
- `digits.html` — the handwritten digit recognition report (Task 3)
- `movies.html` — the movie recommendation report (Task 4)
- `deploy.html` — the spam detector web app and model card report (Task 5)
- `assets/` — the compiled stylesheets and scripts
- `downloads/` — the executed notebooks, READMEs, requirements, datasets, plots, app code and submission ZIPs
- `favicon.svg`
- `.nojekyll` — optional, and hidden by most file managers. This site has no file or folder whose
  name starts with `_`, so GitHub Pages works fine without it. Skip it if you cannot see it.
