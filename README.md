# BevoFilms — GitHub Pages + NocoDB (connected)

This Vite + React website is configured to read its movie catalog directly from the NocoDB public read-only records endpoint. The default endpoint is already set in `src/main.jsx`; no environment variable is required for the basic setup.


## NocoDB table
- Base ID: `3f456672-b8a8-4b4a-a0a4-0c4ab1237f9a`
- Movies Table ID: `m2zly3kwhim6n8l`
- Default API endpoint: `https://app.nocodb.com/api/v3/data/3f456672-b8a8-4b4a-a0a4-0c4ab1237f9a/m2zly3kwhim6n8l/records?pageSize=100`

The frontend maps these fields when available: `Name`, `Translator`, `Country`, `Description`, `Categories`, `Image URL`, `Banner URL`, `Video URL`, `Featured`, `Recommended`, `Published`, `Views`, `Year`, `Seasons`, `Rating`, and `Download URL`. Category filters are generated from the live catalog.

**Important:** this static website makes the read-only catalog endpoint visible to visitors. Do not use it for private records and never put a NocoDB secret token in the GitHub repository or a `VITE_` variable. If the endpoint is not publicly readable or CORS is blocked, use a protected server-side proxy instead. The site shows a connection status near the catalog title; if it fails, demo content is displayed.

## Deploy to GitHub Pages
1. Upload/extract the contents of this ZIP to the root of your repository (keep `src/`, `public/`, `package.json`, `vite.config.js`, `index.html`, and `.github/workflows/pages.yml`).
2. Commit and push to the `main` branch.
3. In repository **Settings → Pages**, select **GitHub Actions** as the source.
4. The workflow automatically builds and publishes the website on pushes to `main`.

If using a different endpoint, add GitHub Actions repository variable `VITE_NOCODB_PUBLIC_ENDPOINT` under **Settings → Secrets and variables → Actions → Variables**. The variable is public at build time and must contain a read-only endpoint only.

## Local run
- Node.js 20+
- `npm install`
- `npm run dev`
- `npm run build`

## Catalog editing
Add/edit catalog rows in NocoDB. The website fetches the catalog on page load. For the `Featured` hero, set `Featured` to true. Set category and image/video URL fields consistently. Only publish media links that you own or have permission to distribute.
