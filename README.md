# CoachPro Landing Page

A modern, responsive landing page for CoachPro - an all-in-one management system for tennis coaches.

## 🚀 Quick Deploy to Vercel

### Step 1: Push to GitHub

1. **Create a new repository on GitHub:**
   - Go to https://github.com/new
   - Name it (e.g., "coachpro-landing")
   - Make it public or private (your choice)
   - **Don't** initialize with README, .gitignore, or license (we already have these)
   - Click "Create repository"

2. **Upload your code to GitHub:**
   - If you have Git installed, use:
     ```bash
     cd "/Users/shravansenthil/Downloads/CoachPro Cursor/coach-pro"
     git init
     git add .
     git commit -m "Initial commit"
     git branch -M main
     git remote add origin https://github.com/YOUR_USERNAME/YOUR_REPO_NAME.git
     git push -u origin main
     ```
   - **OR** use GitHub Desktop app
   - **OR** drag and drop files directly on GitHub (if repository is empty)

### Step 2: Deploy on Vercel

1. **Go to Vercel:**
   - Visit https://vercel.com
   - Click "Sign Up" or "Log In"
   - Sign in with your GitHub account

2. **Import your project:**
   - Click "Add New..." → "Project"
   - Find and select your GitHub repository
   - Click "Import"

3. **Configure (usually auto-detected):**
   - **Framework Preset:** Next.js (auto-detected)
   - **Build Command:** `pnpm build` (or leave default)
   - **Output Directory:** `.next` (auto-detected)
   - **Install Command:** `pnpm install` (or leave default)

4. **Deploy:**
   - Click "Deploy"
   - Wait 2-3 minutes for build to complete
   - Your site will be live! 🎉

### Step 3: Access Your Site

- Vercel will give you a URL like: `https://your-project.vercel.app`
- You can customize the domain in Vercel settings
- Every push to GitHub will automatically redeploy your site

## 📁 Project Structure

```
coach-pro/
├── app/
│   ├── layout.tsx      # Root layout with theme provider
│   ├── page.tsx        # Main landing page
│   └── globals.css     # Global styles and Tailwind config
├── components/
│   ├── ui/             # shadcn/ui components
│   ├── mode-toggle.tsx # Dark mode toggle
│   └── theme-provider.tsx # Theme context provider
├── public/
│   └── images/         # Static images
└── package.json        # Dependencies
```

## 🛠️ Technologies Used

- **Next.js 14** - React framework
- **TypeScript** - Type safety
- **Tailwind CSS** - Styling
- **shadcn/ui** - UI components
- **Framer Motion** - Animations
- **next-themes** - Dark mode support

## ✅ Pre-Deployment Fixes Applied

- ✅ PostCSS configured with autoprefixer
- ✅ All Radix UI dependencies added
- ✅ CSS import path fixed
- ✅ Build configuration optimized

## 📝 Notes

- No Node.js installation needed for Vercel deployment
- Vercel automatically builds and deploys on every Git push
- All styles and components are properly configured
- Images are set to unoptimized mode for compatibility

## 🆘 Troubleshooting

If deployment fails:
1. Check Vercel build logs for errors
2. Ensure all files are pushed to GitHub
3. Verify `package.json` has all dependencies
4. Check that `postcss.config.mjs` includes autoprefixer

---

**Ready to deploy?** Follow Step 1 and Step 2 above! 🚀
