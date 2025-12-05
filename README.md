# Portfolio Website

A spectacular, modern portfolio website built with Vue.js 3, featuring 3D elements, dark mode, rainbow cursor effects, and stunning animations.

## ✨ Features

- **🎨 Dark Mode Design** - Elegant dark theme with colorful gradients
- **🌈 Rainbow Cursor Effects** - Interactive paint-like effects that follow your mouse
- **🎯 3D Elements** - Animated 3D cube and interactive components
- **✨ Modern Animations** - Smooth GSAP animations and transitions
- **📱 Fully Responsive** - Works perfectly on all devices
- **⚡ High Performance** - Optimized with Vite and lazy loading
- **🎭 Glass Morphism** - Beautiful glass-effect cards and components
- **🌟 Particle Background** - Animated particle network in the background

## 🚀 Quick Start

### Prerequisites

- Node.js 18+ and npm/yarn/pnpm

### Installation

1. Clone the repository:
```bash
git clone <your-repo-url>
cd portfolio-website
```

2. Install dependencies:
```bash
npm install
```

3. Start the development server:
```bash
npm run dev
```

4. Open your browser and visit `http://localhost:3000`

### Build for Production

```bash
npm run build
```

The built files will be in the `dist` directory.

## 🛠️ Tech Stack

- **Vue.js 3** - Progressive JavaScript framework
- **Vite** - Next generation frontend tooling
- **Tailwind CSS** - Utility-first CSS framework
- **GSAP** - Professional-grade animation library
- **Three.js** - 3D graphics library
- **Lenis** - Smooth scrolling library
- **TypeScript** - Type-safe JavaScript (optional)

## 📁 Project Structure

```
portfolio-website/
├── src/
│   ├── components/
│   │   ├── HeroSection.vue
│   │   ├── AboutSection.vue
│   │   ├── SkillsSection.vue
│   │   ├── ExperienceSection.vue
│   │   ├── ProjectsSection.vue
│   │   ├── ContactSection.vue
│   │   ├── Footer.vue
│   │   ├── ParticlesBackground.vue
│   │   └── ... (other components)
│   ├── App.vue
│   ├── main.js
│   └── style.css
├── index.html
├── package.json
├── vite.config.js
└── tailwind.config.js
```

## 🎨 Customization

### Update Your Information

1. **Personal Details**: Edit `src/components/HeroSection.vue` and `src/components/AboutSection.vue`
2. **Skills**: Update `src/components/SkillsSection.vue`
3. **Experience**: Modify `src/components/ExperienceSection.vue`
4. **Projects**: Edit `src/components/ProjectsSection.vue`
5. **Contact**: Update `src/components/ContactSection.vue` with your email and social links

### Color Scheme

Edit the gradient colors in:
- `tailwind.config.js` for theme colors
- Component files for specific gradients
- `src/style.css` for CSS variables

### Animations

Adjust animation timing and effects in:
- Component files using GSAP
- `tailwind.config.js` for CSS animations
- `src/style.css` for keyframe animations

## 📝 License

This project is open source and available under the MIT License.

## 🤝 Contributing

Feel free to fork this project and customize it for your own portfolio!

## 📧 Contact

Update the contact information in `src/components/ContactSection.vue` with your details.

---

Built with ❤️ using Vue.js 3

