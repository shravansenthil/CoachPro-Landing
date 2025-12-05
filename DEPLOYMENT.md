# Deployment Guide for CoachPro

## Prerequisites
1. Install Node.js from https://nodejs.org/ (LTS version)
2. Install pnpm: `npm install -g pnpm`

## Build Steps

### 1. Install Dependencies
```bash
cd "/Users/shravansenthil/Downloads/CoachPro Cursor/coach-pro"
pnpm install
```

### 2. Build for Production
```bash
pnpm build
```

### 3. Test Production Build Locally
```bash
pnpm start
```

## Deployment Options

### Vercel (Recommended - Easiest)
1. Push your code to GitHub/GitLab/Bitbucket
2. Go to https://vercel.com
3. Sign up with your Git provider
4. Click "New Project" → Import repository
5. Vercel auto-detects Next.js settings
6. Click "Deploy"

**No manual build needed - Vercel builds it for you!**

### Netlify
1. Push code to Git repository
2. Go to https://netlify.com
3. Sign up and click "Add new site"
4. Import from Git
5. Build settings:
   - Build command: `pnpm build`
   - Publish directory: `.next`
6. Deploy

### Other Platforms
- **Railway**: https://railway.app
- **Render**: https://render.com
- **AWS Amplify**: https://aws.amazon.com/amplify/
- **DigitalOcean App Platform**: https://www.digitalocean.com/products/app-platform

## Important Notes

- Your project is configured with `images: { unoptimized: true }` which works well for static exports
- All dependencies are already in `package.json`
- PostCSS and Tailwind are properly configured
- The CSS import path has been fixed in `layout.tsx`

## Troubleshooting

If styles don't load after deployment:
1. Check that `postcss.config.mjs` includes autoprefixer ✅ (already fixed)
2. Verify all Radix UI dependencies are installed ✅ (already added)
3. Ensure CSS import path is correct ✅ (already fixed to `./globals.css`)
