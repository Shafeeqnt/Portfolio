<template>
  <div id="app" class="min-h-screen bg-[#0a0a0a] text-white overflow-hidden">
    <!-- Custom Cursor -->
    <div ref="cursor" id="custom-cursor"></div>
    
    <!-- Rainbow Paint Effect Container -->
    <div ref="paintContainer"></div>
    
    <!-- Main Content -->
    <HeroSection />
    <AboutSection />
    <SkillsSection />
    <ExperienceSection />
    <ProjectsSection />
    <ContactSection />
    <Footer />
    
    <!-- Background Particles -->
    <ParticlesBackground />
    
    <!-- Sparkler Effects -->
    <SparklerEffect />
  </div>
</template>

<script setup>
import { ref, onMounted, onUnmounted } from 'vue'
import HeroSection from './components/HeroSection.vue'
import AboutSection from './components/AboutSection.vue'
import SkillsSection from './components/SkillsSection.vue'
import ExperienceSection from './components/ExperienceSection.vue'
import ProjectsSection from './components/ProjectsSection.vue'
import ContactSection from './components/ContactSection.vue'
import Footer from './components/Footer.vue'
import ParticlesBackground from './components/ParticlesBackground.vue'
import SparklerEffect from './components/SparklerEffect.vue'

const cursor = ref(null)
const paintContainer = ref(null)
let paintElements = []

let cursorX = 0
let cursorY = 0
let lastMouseX = 0
let lastMouseY = 0
let isMoving = false

const handleMouseMove = (e) => {
  const x = e.clientX
  const y = e.clientY
  
  cursorX = x
  cursorY = y
  isMoving = true
  
  // Smooth magnetic cursor
  if (cursor.value) {
    const rect = cursor.value.getBoundingClientRect()
    const currentX = rect.left + rect.width / 2
    const currentY = rect.top + rect.height / 2
    
    const dx = x - currentX
    const dy = y - currentY
    
    // Smooth following with easing
    const ease = 0.15
    cursor.value.style.left = (currentX + dx * ease - 10) + 'px'
    cursor.value.style.top = (currentY + dy * ease - 10) + 'px'
  }
  
  // Create elegant trail effect
  createElegantTrail(x, y)
  
  lastMouseX = x
  lastMouseY = y
  
  // Reset moving flag
  clearTimeout(window.cursorTimeout)
  window.cursorTimeout = setTimeout(() => {
    isMoving = false
  }, 100)
}

const createElegantTrail = (x, y) => {
  if (!paintContainer.value) return
  
  // Only create trail when moving fast enough
  const dx = x - lastMouseX
  const dy = y - lastMouseY
  const distance = Math.sqrt(dx * dx + dy * dy)
  
  if (distance < 2) return
  
  // Create smooth gradient trail
  const trail = document.createElement('div')
  trail.className = 'elegant-trail'
  
  const hue = ((x + y) / 10) % 360
  const length = Math.min(distance * 0.5, 100)
  const angle = Math.atan2(dy, dx) * (180 / Math.PI)
  
  trail.style.width = length + 'px'
  trail.style.height = '2px'
  trail.style.left = lastMouseX + 'px'
  trail.style.top = lastMouseY + 'px'
  trail.style.background = `linear-gradient(to right, 
    hsla(${hue}, 100%, 70%, 0.8),
    hsla(${(hue + 60) % 360}, 100%, 70%, 0.4),
    transparent
  )`
  trail.style.transform = `rotate(${angle}deg)`
  trail.style.transformOrigin = 'left center'
  trail.style.boxShadow = `0 0 10px hsla(${hue}, 100%, 70%, 0.6)`
  
  paintContainer.value.appendChild(trail)
  paintElements.push(trail)
  
  // Fade out
  let opacity = 1
  const fadeInterval = setInterval(() => {
    opacity -= 0.08
    if (opacity <= 0) {
      trail.remove()
      paintElements = paintElements.filter(el => el !== trail)
      clearInterval(fadeInterval)
    } else {
      trail.style.opacity = opacity
    }
  }, 20)
}

const handleMouseEnter = () => {
  if (cursor.value) {
    cursor.value.style.transform = 'scale(1.5)'
  }
}

const handleMouseLeave = () => {
  if (cursor.value) {
    cursor.value.style.transform = 'scale(1)'
  }
}

onMounted(() => {
  // Initialize last mouse position
  if (typeof window !== 'undefined') {
    lastMouseX = window.innerWidth / 2
    lastMouseY = window.innerHeight / 2
    cursorX = lastMouseX
    cursorY = lastMouseY
  }
  
  window.addEventListener('mousemove', handleMouseMove, { passive: true })
  document.addEventListener('mouseenter', handleMouseEnter)
  document.addEventListener('mouseleave', handleMouseLeave)
})

onUnmounted(() => {
  window.removeEventListener('mousemove', handleMouseMove)
  document.removeEventListener('mouseenter', handleMouseEnter)
  document.removeEventListener('mouseleave', handleMouseLeave)
  paintElements.forEach(el => el.remove())
})
</script>

<style scoped>
/* Only hide cursor on desktop */
@media (hover: hover) and (pointer: fine) {
  #app {
    cursor: none;
  }
}

/* Show default cursor on mobile/touch devices */
@media (hover: none) or (pointer: coarse) {
  #custom-cursor {
    display: none;
  }
}
</style>

