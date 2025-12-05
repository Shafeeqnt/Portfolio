# Portfolio Website - Setup Guide

## 🚀 Quick Start

### 1. Install Dependencies

```bash
npm install
```

This will install all required packages including:
- Vue.js 3
- Vite
- Tailwind CSS
- GSAP (for animations)
- Three.js (for 3D elements)
- Lenis (for smooth scrolling)

### 2. Run Development Server

```bash
npm run dev
```

Open your browser to `http://localhost:3000`

### 3. Customize Your Content

#### Update Personal Information

1. **Hero Section** (`src/components/HeroSection.vue`):
   - Update name and tagline
   - Modify description text

2. **About Section** (`src/components/AboutSection.vue`):
   - Update your bio and experience description
   - Modify stats (years, projects, etc.)

3. **Skills Section** (`src/components/SkillsSection.vue`):
   - Update technology stack array
   - Modify skill cards as needed

4. **Experience Section** (`src/components/ExperienceSection.vue`):
   - Update experience array with your work history
   - Add/remove experience items

5. **Projects Section** (`src/components/ProjectsSection.vue`):
   - Update projects array with your actual projects
   - Add project details, technologies, highlights

6. **Contact Section** (`src/components/ContactSection.vue`):
   - Update email address
   - Add your LinkedIn profile URL
   - Update social media links

### 4. Build for Production

```bash
npm run build
```

The optimized files will be in the `dist` folder, ready to deploy!

## 📦 Deployment

### Deploy to Vercel

1. Push your code to GitHub
2. Import the repository in Vercel
3. Vercel will auto-detect Vue.js and deploy

### Deploy to Netlify

1. Push your code to GitHub
2. In Netlify, click "New site from Git"
3. Select your repository
4. Build command: `npm run build`
5. Publish directory: `dist`

### Deploy to GitHub Pages

1. Install gh-pages: `npm install -D gh-pages`
2. Add to package.json scripts:
   ```json
   "deploy": "npm run build && gh-pages -d dist"
   ```
3. Run: `npm run deploy`

## 🎨 Customization Tips

### Change Colors

Edit `tailwind.config.js` to modify the color scheme:
```js
colors: {
  'rainbow-start': '#your-color',
  'rainbow-end': '#your-color',
}
```

### Modify Animations

- GSAP animations: Edit individual component files
- CSS animations: Modify `src/style.css` or Tailwind config
- 3D cube: Adjust in `src/components/HeroSection.vue`

### Add More Sections

1. Create a new component in `src/components/`
2. Import and add it to `src/App.vue`
3. Style with Tailwind classes

## 🔧 Troubleshooting

### Port already in use

Change the port in `vite.config.js`:
```js
server: {
  port: 3001, // Change this
}
```

### Build errors

Clear node_modules and reinstall:
```bash
rm -rf node_modules package-lock.json
npm install
```

### Animation issues

Ensure GSAP ScrollTrigger is properly registered in `src/main.js`

## 📝 Notes

- The rainbow cursor effect works best with a mouse/trackpad
- 3D cube animation is disabled on mobile for performance
- All animations respect `prefers-reduced-motion` for accessibility

## 🆘 Need Help?

Check the main README.md for more information or open an issue on GitHub.

