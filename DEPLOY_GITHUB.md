# 🚀 Deploy to GitHub + Vercel

## Quick Setup (5 minutes)

### Step 1: Create GitHub Repository

1. Go to: https://github.com/new
2. Repository name: `utopia-video-analyzer`
3. Description: "Soccer match video analysis and tagging platform"
4. **Make it Public** (or Private - your choice)
5. **DO NOT** initialize with README, .gitignore, or license
6. Click "Create repository"

### Step 2: Push Code to GitHub

Open terminal in your project folder and run:

```bash
# Initialize git (if not already done)
git init

# Add all files
git add .

# Create first commit
git commit -m "Initial commit: UTOPIA Video Analyzer"

# Add GitHub remote (replace YOUR_USERNAME with your GitHub username)
git remote add origin https://github.com/YOUR_USERNAME/utopia-video-analyzer.git

# Push to GitHub
git branch -M main
git push -u origin main
```

**Windows PowerShell Alternative:**
If git is not installed, you can:
1. Install Git: https://git-scm.com/download/win
2. Or use GitHub Desktop: https://desktop.github.com/
3. Or use the GitHub web interface to upload files

### Step 3: Deploy to Vercel

1. **Go to Vercel**: https://vercel.com/new
2. **Sign in** with GitHub (recommended)
3. **Import Project**: 
   - Click "Import Git Repository"
   - Select your `utopia-video-analyzer` repository
   - Click "Import"
4. **Configure Project**:
   - Framework Preset: **Next.js** (auto-detected)
   - Root Directory: `./` (leave as default)
   - Build Command: `npm run build` (auto-detected)
   - Output Directory: `.next` (auto-detected)
   - Install Command: `npm install` (auto-detected)
5. **Deploy**:
   - Click "Deploy"
   - Wait 2-3 minutes
   - ✨ Your app is live!

### Step 4: Get Your Live URL

After deployment, Vercel will give you:
- **Production URL**: `https://utopia-video-analyzer.vercel.app`
- **Custom Domain**: Option to add your own domain

**Your app is now live and automatically updates on every push to GitHub!**

---

## 🔄 Automatic Deployments

Once connected:
- **Every push to `main` branch** → Auto-deploys to production
- **Pull requests** → Auto-creates preview deployments
- **Zero configuration needed** - It just works!

---

## 📝 Next Steps

### Enable Automatic Deployments

Vercel will automatically:
1. Watch your GitHub repository
2. Deploy on every push
3. Create preview URLs for PRs
4. Run build checks

### Custom Domain (Optional)

1. Go to Vercel Dashboard
2. Select your project
3. Go to Settings → Domains
4. Add your custom domain

---

## 🛠️ Troubleshooting

### Build Fails?

1. Check Vercel logs in dashboard
2. Make sure all dependencies are in `package.json`
3. Verify Node.js version (18+ required)

### Changes Not Deploying?

1. Make sure you pushed to `main` branch
2. Check Vercel dashboard for deployment status
3. Verify GitHub connection in Vercel settings

### Need Help?

- Vercel Docs: https://vercel.com/docs
- GitHub Guides: https://guides.github.com

---

## ✅ Deployment Checklist

- [ ] Created GitHub repository
- [ ] Pushed code to GitHub
- [ ] Connected Vercel to GitHub
- [ ] Deployed successfully
- [ ] Tested live URL
- [ ] Verified auto-deployments work

**That's it! Your app is live and production-ready! 🎉**

