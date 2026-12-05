# PixelSpace

A tiny responsive landing page built with plain HTML, CSS and JavaScript. No build step or dependencies required.

## Run locally

Open `index.html` in your browser, or use the VS Code Live Server extension.

## Publish with GitHub + Vercel

1. Create a new empty GitHub repository named `pixelspace`.
2. In Git Bash, navigate to this folder:
   ```bash
   cd /path/to/pixelspace-site
   ```
3. Initialize and commit:
   ```bash
   git init
   git add .
   git commit -m "Build PixelSpace landing page"
   ```
4. Connect the GitHub repository (replace YOUR-USERNAME):
   ```bash
   git branch -M main
   git remote add origin https://github.com/YOUR-USERNAME/pixelspace.git
   git push -u origin main
   ```
5. Sign in at https://vercel.com, choose **Add New → Project**, import `pixelspace` from GitHub, and deploy.
6. For this static site, leave Framework Preset as **Other**. Leave Build Command and Output Directory empty; deploy the project root.

Every future `git push` to the connected branch will trigger a new Vercel deployment.
