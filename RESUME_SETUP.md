# Resume Download Setup

## 📄 Adding Your Resume

To enable the resume download feature, follow these steps:

### Option 1: Place Resume in Public Folder (Recommended)

1. **Rename your resume file** to: `Mohammed-Shafeeq-NT-Resume.pdf`
2. **Place it in the `public` folder** of your project:
   ```
   D:\MY PORTFOLIO\public\Mohammed-Shafeeq-NT-Resume.pdf
   ```
3. The download button will automatically work!

### Option 2: Update the Resume Path

If your resume has a different name:

1. Place your resume PDF in the `public` folder
2. Update the resume links in:
   - `src/components/HeroSection.vue` (line with `href="/Mohammed-Shafeeq-NT-Resume.pdf"`)
   - `src/components/ContactSection.vue` (line with `href="/Mohammed-Shafeeq-NT-Resume.pdf"`)
3. Replace `Mohammed-Shafeeq-NT-Resume.pdf` with your actual filename

### Option 3: Use External URL

If your resume is hosted online (Google Drive, Dropbox, etc.):

1. Get the direct download link
2. Update the `href` attributes in:
   - `src/components/HeroSection.vue`
   - `src/components/ContactSection.vue`
3. Replace the local path with your URL

## 📝 Current Resume Links

Resume download buttons are already added in:
- ✅ Hero Section (top of page)
- ✅ Contact Section (bottom of page)

Both buttons will download the resume file when clicked.

## 🔧 Testing

After adding your resume:
1. Start the dev server: `npm run dev`
2. Click the "Download Resume" button
3. Verify the PDF downloads correctly

---

**Note:** The resume download feature is already implemented. You just need to add your PDF file to the `public` folder!

