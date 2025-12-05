<template>
  <div 
    class="tech-badge relative px-6 py-3 rounded-full glass-effect backdrop-blur-xl hover:scale-110 transition-all duration-300 cursor-pointer group overflow-hidden"
    @mouseenter="animateBadge"
  >
    <!-- Animated Background -->
    <div 
      class="absolute inset-0 rounded-full opacity-0 group-hover:opacity-100 transition-opacity duration-300"
      :style="{ background: `linear-gradient(135deg, ${getRandomColor()}, ${getRandomColor()})` }"
    ></div>
    
    <span class="relative z-10 text-white font-medium">{{ name }}</span>
    
    <!-- Glow Effect -->
    <div class="absolute inset-0 rounded-full opacity-0 group-hover:opacity-50 blur-xl transition-opacity duration-300 bg-gradient-to-r from-pink-500 to-cyan-500"></div>
  </div>
</template>

<script setup>
import { ref } from 'vue'

defineProps({
  name: String
})

const colors = [
  '#ff0080', '#00ff80', '#0080ff', '#ff8000', '#8000ff', '#00ffff', '#ff00ff'
]

const getRandomColor = () => {
  return colors[Math.floor(Math.random() * colors.length)]
}

const animateBadge = (e) => {
  const badge = e.currentTarget
  badge.style.transform = 'scale(1.1) rotate(5deg)'
  
  setTimeout(() => {
    badge.style.transform = 'scale(1.1) rotate(-5deg)'
  }, 100)
  
  setTimeout(() => {
    badge.style.transform = 'scale(1.1) rotate(0deg)'
  }, 200)
}
</script>

