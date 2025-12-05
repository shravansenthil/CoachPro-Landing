# 📤 Upload Files to GitHub from Finder - Step by Step

## Method 1: Direct Upload via GitHub Website (Easiest!)

### Step 1: Create Empty Repository on GitHub
1. Go to https://github.com/new
2. **Repository name:** `coachpro-landing` (or any name you like)
3. **Description:** (optional) "CoachPro Landing Page"
4. Choose **Public** or **Private**
5. **IMPORTANT:** Do NOT check any boxes (no README, no .gitignore, no license)
6. Click **"Create repository"**

### Step 2: Upload Files via Web Interface
1. After creating the repository, you'll see a page with "Quick setup" instructions
2. Look for a link that says **"uploading an existing file"** or scroll down
3. Click **"uploading an existing file"** link
4. You'll see a drag-and-drop area

### Step 3: Select All Files from Finder
1. Open **Finder**
2. Navigate to: `/Users/shravansenthil/Downloads/CoachPro Cursor/coach-pro`
3. **Select ALL files and folders** in that directory:
   - Click once in the folder
   - Press `Cmd + A` (to select all)
   - Or manually select: app, components, lib, public, styles, hooks folders AND all the config files

### Step 4: Drag and Drop
1. **Drag all selected files** from Finder
2. **Drop them** into the GitHub upload area
3. Wait for files to upload (you'll see progress)

### Step 5: Commit
1. Scroll down to the bottom
2. In "Commit changes" section:
   - **Commit message:** "Initial commit"
3. Choose **"Commit directly to the main branch"**
4. Click **"Commit changes"**

**Done!** Your files are now on GitHub! 🎉

---

## Method 2: Using GitHub Desktop App (Alternative)

If you prefer a desktop app:

### Step 1: Download GitHub Desktop
1. Go to https://desktop.github.com/
2. Download and install GitHub Desktop
3. Sign in with your GitHub account

### Step 2: Create Repository
1. In GitHub Desktop, click **"File" → "New Repository"**
2. **Name:** `coachpro-landing`
3. **Local Path:** Click "Choose" and navigate to:
   `/Users/shravansenthil/Downloads/CoachPro Cursor/`
4. **Description:** (optional)
5. Check **"Initialize this repository with a README"** (we'll replace it)
6. Click **"Create Repository"**

### Step 3: Copy Files
1. Copy all files from: `coach-pro` folder
2. Paste them into the repository folder you just created
3. GitHub Desktop will detect the changes

### Step 4: Commit and Push
1. In GitHub Desktop, you'll see all your files listed
2. At the bottom, type commit message: "Initial commit"
3. Click **"Commit to main"**
4. Click **"Publish repository"** (top right)
5. Choose to make it Public or Private
6. Click **"Publish Repository"**

**Done!** Your files are on GitHub! 🎉

---

## Which Method Should You Use?

- **Method 1 (Web Upload):** Easiest, no software needed, works immediately
- **Method 2 (GitHub Desktop):** Better for future updates, easier to push changes later

**Recommendation:** Start with Method 1 for the initial upload, then use Method 2 for future updates.

---

## After Uploading to GitHub

Once your files are on GitHub, proceed to Vercel:
1. Go to https://vercel.com
2. Sign in with GitHub
3. Click "Add New..." → "Project"
4. Select your repository
5. Click "Deploy"

That's it! 🚀
