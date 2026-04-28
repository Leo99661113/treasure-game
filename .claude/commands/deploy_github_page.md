# Deploy to GitHub Pages

Deploy this project to GitHub Pages by following these steps.

## Prerequisites

- A GitHub repository for this project
- Git installed and configured

## Steps

1. Install `gh-pages` package:
```bash
npm install --save-dev gh-pages
```

2. Add the following scripts to `package.json`:
```json
"predeploy": "npm run build",
"deploy": "gh-pages -d build"
```

3. Add `base` to `vite.config.ts` (replace `<REPO_NAME>` with your GitHub repository name):
```ts
export default defineConfig({
  base: '/<REPO_NAME>/',
  // ...existing config
})
```

4. Initialize git and push to GitHub if not already done:
```bash
git init
git add .
git commit -m "initial commit"
git remote add origin https://github.com/<USERNAME>/<REPO_NAME>.git
git push -u origin main
```

5. Deploy to GitHub Pages:
```bash
npm run deploy
```

## Notes

- Build output directory is `build/` (configured in `vite.config.ts`)
- The `gh-pages` package will push the `build/` folder to the `gh-pages` branch automatically
- After deploying, enable GitHub Pages in your repository settings:
  - Go to **Settings → Pages**
  - Set source to the `gh-pages` branch
- Your site will be available at: `https://<USERNAME>.github.io/<REPO_NAME>/`
- If assets (images/audio) fail to load, double-check the `base` path in `vite.config.ts`
