# 🚀 Deploy Your Portfolio to Vercel (Free)

Complete guide to deploy your portfolio website on Vercel for free!

---

## ✅ Prerequisites

- GitHub account (free)
- Your portfolio code ready
- Git installed on your computer

---

## 📦 Step 1: Prepare Your Code

### 1.1 Create a GitHub Repository

1. Go to [GitHub.com](https://github.com) and sign in
2. Click the **"+"** icon → **"New repository"**
3. Name it: `portfolio-website` (or any name you like)
4. Set to **Public** (or Private if you have GitHub Pro)
5. Click **"Create repository"**

### 1.2 Push Your Code to GitHub

Open your terminal in the project folder and run:

```bash
# Initialize git (if not already done)
git init

# Add all files
git add .

# Commit your code
git commit -m "Initial commit: Portfolio website"

# Add your GitHub repository (replace YOUR_USERNAME with your GitHub username)
git remote add origin https://github.com/YOUR_USERNAME/portfolio-website.git

# Push to GitHub
git branch -M main
git push -u origin main
```

**Example:**
```bash
git remote add origin https://github.com/shafeeqnt/portfolio-website.git
```

---

## 🌐 Step 2: Deploy on Vercel

### 2.1 Sign Up / Login to Vercel

1. Go to [vercel.com](https://vercel.com)
2. Click **"Sign Up"** or **"Login"**
3. Choose **"Continue with GitHub"** (easiest option)
4. Authorize Vercel to access your GitHub

### 2.2 Import Your Repository

1. In Vercel dashboard, click **"Add New..."** → **"Project"**
2. You'll see your GitHub repositories
3. Find and click **"Import"** next to your portfolio repository

### 2.3 Configure Build Settings

Vercel will auto-detect Vue.js! Just verify these settings:

- **Framework Preset**: `Vite`
- **Root Directory**: `./` (leave as is)
- **Build Command**: `npm run build` (auto-filled)
- **Output Directory**: `dist` (auto-filled)
- **Install Command**: `npm install` (auto-filled)

### 2.4 Environment Variables (Optional)

If you don't have any, skip this step. Click **"Deploy"**!

---

## 🎉 Step 3: Deploy!

1. Click the **"Deploy"** button
2. Wait 1-2 minutes for deployment
3. **Your site is live!** 🎊

You'll get a URL like:
- `https://portfolio-website.vercel.app`
- Or a custom name if you set one

---

## 🔧 Step 4: Add Your Resume PDF

### Option 1: Upload via GitHub

1. Go to your GitHub repository
2. Click **"Add file"** → **"Upload files"**
3. Navigate to your project folder → `public` folder
4. Upload your resume PDF as: `Mohammed-Shafeeq-NT-Resume.pdf`
5. Commit the changes
6. Vercel will auto-deploy the update!

### Option 2: Upload Directly to Vercel

1. Go to Vercel dashboard → Your project
2. Go to **"Settings"** → **"Files"**
3. Upload your resume PDF to the `public` folder

---

## 📸 Step 5: Add Your Images

### Add Profile Image

1. Add your profile photo to `public` folder as `profile-image.jpg`
2. Recommended size: 800x800px or 1000x1000px
3. Format: JPG, PNG, or WebP

### Add Project Images

1. Add project screenshots to `public` folder:
   - `project-1.jpg`
   - `project-2.jpg`
   - `project-3.jpg`
   - `project-4.jpg`

2. Update `src/components/ProjectsSection.vue`:
```javascript
const projects = ref([
  {
    title: 'Enterprise SaaS Platform',
    image: '/project-1.jpg',  // Add this line
    // ... rest of project data
  },
  // ... other projects
])
```

3. Commit and push to GitHub
4. Vercel auto-deploys!

---

## 🔄 Auto-Deployments

**Every time you push to GitHub, Vercel automatically deploys!**

Just:
```bash
git add .
git commit -m "Update portfolio"
git push
```

Vercel will rebuild and deploy automatically! ✨

---

## 🎨 Custom Domain (Optional)

Want a custom domain like `shafeeq.dev`?

1. Go to Vercel dashboard → Your project
2. Click **"Settings"** → **"Domains"**
3. Add your domain
4. Follow DNS setup instructions
5. Wait for DNS propagation (up to 48 hours)

---

## 📝 Project Structure for Vercel

Make sure your `package.json` has these scripts:

```json
{
  "scripts": {
    "dev": "vite",
    "build": "vite build",
    "preview": "vite preview"
  }
}
```

✅ You already have this!

---

## 🐛 Troubleshooting

### Build Fails?

1. Check Vercel build logs
2. Make sure all dependencies are in `package.json`
3. Check for errors in console

### Images Not Showing?

1. Make sure images are in `public` folder
2. Use paths starting with `/` (e.g., `/profile-image.png`)
3. Check image file names match exactly

### Resume Download Not Working?

1. Make sure resume PDF is in `public` folder
2. Filename should match: `Mohammed-Shafeeq-NT-Resume.pdf`
3. Or update the filename in HeroSection.vue and ContactSection.vue

---

## 📊 Vercel Features (Free Tier)

✅ **Unlimited deployments**
✅ **100GB bandwidth per month**
✅ **Automatic HTTPS**
✅ **Custom domains**
✅ **Preview deployments for PRs**
✅ **Analytics (optional)**
✅ **Fast global CDN**

---

## 🎯 Quick Checklist

Before deploying:
- [ ] Code pushed to GitHub
- [ ] All dependencies in package.json
- [ ] Resume PDF ready (add after deploy)
- [ ] Profile image ready (add after deploy)
- [ ] Project images ready (add after deploy)

After deploying:
- [ ] Test your live site
- [ ] Check all links work
- [ ] Test resume download
- [ ] Test on mobile
- [ ] Share your portfolio link! 🎉

---

## 🔗 Useful Links

- [Vercel Dashboard](https://vercel.com/dashboard)
- [Vercel Documentation](https://vercel.com/docs)
- [Vue.js on Vercel Guide](https://vercel.com/guides/deploying-vuejs-to-vercel)

---

**Your portfolio is now live! Share it with the world! 🌟**

Need help? Check Vercel's documentation or their support chat.

