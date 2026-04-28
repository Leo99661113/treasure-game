# Deploy to Vercel

Deploy this project to Vercel by following these steps:

## Steps

1. Install Vercel CLI if not already installed:
```bash
npm install -g vercel
```

2. Login to Vercel:
```bash
vercel login
```

3. Build the project:
```bash
npm run build
```

4. Deploy to Vercel:
```bash
vercel --prod
```

## Notes

- Build output directory is `build/` (configured in `vite.config.ts`)
- The project will be deployed as a static site
- On first deploy, Vercel CLI will ask you to configure the project settings:
  - Framework: Vite
  - Build command: `npm run build`
  - Output directory: `build`
