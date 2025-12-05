# 📸 Image Setup Guide

Add high-quality images to make your portfolio stand out!

---

## 🖼️ Required Images

### 1. Profile Image

**Location:** `public/profile-image.jpg`

**Requirements:**
- Size: 800x800px to 1200x1200px (square)
- Format: JPG, PNG, or WebP
- Quality: High resolution
- Subject: Professional headshot or profile photo

**Tips:**
- Use a clear, professional photo
- Good lighting
- Plain or blurred background works best
- Face should be clearly visible

---

### 2. Project Images (Optional but Recommended)

Add screenshots or mockups of your projects:

**Location:** `public/` folder

**File Names:**
- `project-1.jpg` - First project
- `project-2.jpg` - Second project  
- `project-3.jpg` - Third project
- `project-4.jpg` - Fourth project

**Requirements:**
- Size: 1200x600px (2:1 ratio) or 1200x800px
- Format: JPG, PNG, or WebP
- Quality: High resolution
- Show your project UI/design

**Tips:**
- Use actual screenshots from your projects
- Or create mockups/demos
- Show the best features of each project
- Consistent style across all images

---

## 📝 How to Add Images

### Step 1: Prepare Your Images

1. **Resize images** to recommended sizes
2. **Optimize** images for web (use tools like TinyPNG)
3. **Rename** files to match names above

### Step 2: Add to Public Folder

1. Open your project folder
2. Navigate to `public` folder
3. Copy your images there

### Step 3: Update Project Data (for project images)

Edit `src/components/ProjectsSection.vue`:

```javascript
const projects = ref([
  {
    title: 'Enterprise SaaS Platform',
    image: '/project-1.jpg',  // Add this line
    description: '...',
    // ... rest of project data
  },
  {
    title: 'AI-Powered Content Platform',
    image: '/project-2.jpg',  // Add this line
    description: '...',
    // ... rest of project data
  },
  // ... add image to other projects too
])
```

### Step 4: Test

1. Run `npm run dev`
2. Check if images load correctly
3. Verify they look good on mobile too

---

## 🎨 Image Optimization Tips

### Tools for Optimization:

1. **TinyPNG** - [tinypng.com](https://tinypng.com)
   - Compresses images without losing quality
   - Free to use

2. **Squoosh** - [squoosh.app](https://squoosh.app)
   - Google's image optimization tool
   - Compare before/after quality

3. **ImageMagick** (Command Line)
   ```bash
   convert input.jpg -resize 800x800 -quality 85 output.jpg
   ```

### Recommended File Sizes:

- Profile image: < 200KB
- Project images: < 300KB each

---

## 📱 Mobile Considerations

- Images will automatically resize on mobile
- Make sure important content is centered in images
- Test on actual mobile devices

---

## 🚀 After Adding Images

1. Commit changes:
   ```bash
   git add public/
   git commit -m "Add profile and project images"
   git push
   ```

2. If deployed on Vercel, it will auto-update!

---

## ❓ Troubleshooting

### Image Not Showing?

1. Check file name matches exactly (case-sensitive)
2. Make sure file is in `public` folder
3. Use path starting with `/` (e.g., `/profile-image.jpg`)
4. Check browser console for errors

### Image Too Large?

1. Optimize using TinyPNG
2. Reduce dimensions if needed
3. Consider using WebP format

### Fallback Working?

If your image doesn't load, a gradient placeholder will show. That's normal! Just make sure your image file exists.

---

## 📋 Checklist

- [ ] Profile image added to `public/profile-image.jpg`
- [ ] Project images added (optional)
- [ ] Images optimized for web
- [ ] Project data updated with image paths
- [ ] Tested locally
- [ ] Images look good on mobile

---

**Your portfolio will look amazing with high-quality images! 🎨**

