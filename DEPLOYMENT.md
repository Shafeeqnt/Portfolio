# Deployment Guide

## 🚀 Deploy Your Portfolio Website

Your portfolio website is ready to deploy! Here are the best platforms and steps:

## Option 1: Vercel (Recommended)

Vercel is perfect for Vue.js applications and offers:
- ✅ Automatic deployments from GitHub
- ✅ Free hosting
- ✅ Custom domains
- ✅ HTTPS by default
- ✅ Fast global CDN

### Steps:

1. **Push your code to GitHub**
   ```bash
   git init
   git add .
   git commit -m "Initial commit: Portfolio website"
   git branch -M main
   git remote add origin https://github.com/yourusername/portfolio.git
   git push -u origin main
   ```

2. **Deploy on Vercel**
   - Go to [vercel.com](https://vercel.com)
   - Sign up/Login with GitHub
   - Click "New Project"
   - Import your repository
   - Vercel auto-detects Vue.js settings
   - Click "Deploy"

3. **Your site is live!** 🎉
   - Get your live URL (e.g., `yourportfolio.vercel.app`)
   - Add custom domain if desired

## Option 2: Netlify

Netlify offers similar features with a great developer experience.

### Steps:

1. **Push to GitHub** (same as above)

2. **Deploy on Netlify**
   - Go to [netlify.com](https://netlify.com)
   - Sign up/Login with GitHub
   - Click "Add new site" → "Import an existing project"
   - Select your repository
   - Build settings:
     - Build command: `npm run build`
     - Publish directory: `dist`
   - Click "Deploy site"

3. **Done!** Your site is live on Netlify

## Option 3: GitHub Pages

Free hosting directly from your GitHub repository.

### Steps:

1. **Install gh-pages package**
   ```bash
   npm install -D gh-pages
   ```

2. **Update package.json**
   Add these scripts:
   ```json
   {
     "scripts": {
       "predeploy": "npm run build",
       "deploy": "gh-pages -d dist"
     },
     "homepage": "https://yourusername.github.io/portfolio"
   }
   ```

3. **Update vite.config.js**
   ```js
   export default defineConfig({
     base: '/portfolio/', // Replace 'portfolio' with your repo name
     plugins: [vue()],
     // ... rest of config
   })
   ```

4. **Deploy**
   ```bash
   npm run deploy
   ```

5. **Enable GitHub Pages**
   - Go to repository Settings → Pages
   - Source: Select `gh-pages` branch
   - Your site: `https://yourusername.github.io/portfolio`

## 🌐 Custom Domain Setup

### For Vercel/Netlify:

1. **Add domain in dashboard**
   - Go to project settings
   - Add your custom domain

2. **Configure DNS**
   - Add A/CNAME records as instructed
   - Wait for DNS propagation (can take up to 48 hours)

3. **SSL is automatic!** 🔒

## 📝 Before Deploying

Make sure you've updated:

- [ ] Contact email in `src/components/ContactSection.vue`
- [ ] LinkedIn profile URL
- [ ] Social media links
- [ ] Your name and title
- [ ] Experience and projects
- [ ] Skills and technologies
- [ ] About section content

## 🔍 SEO Optimization

After deployment:

1. **Update meta tags** in `index.html`:
   - Title
   - Description
   - Open Graph tags for social sharing

2. **Submit to Google Search Console**
   - Add your site
   - Submit sitemap (if you add one)

3. **Test your site**
   - Check mobile responsiveness
   - Test all links
   - Verify contact form/links work

## 📊 Performance Tips

1. **Optimize images** before adding
2. **Lazy load** heavy components
3. **Use WebP format** for images
4. **Enable compression** (automatic on Vercel/Netlify)

## 🎯 Next Steps

1. ✅ Deploy your site
2. ✅ Share on LinkedIn
3. ✅ Add to your resume
4. ✅ Update GitHub profile
5. ✅ Share on social media

**Your portfolio is ready to impress recruiters! 🚀**

