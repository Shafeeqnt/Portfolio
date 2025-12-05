<template>
  <div 
    class="skill-card glass-effect rounded-2xl p-6 backdrop-blur-xl hover:scale-105 transition-all duration-300 cursor-pointer group relative overflow-hidden"
    @mouseenter="handleHover"
  >
    <!-- Gradient Overlay on Hover -->
    <div 
      class="absolute inset-0 opacity-0 group-hover:opacity-20 transition-opacity duration-300"
      :class="`bg-gradient-to-br ${color}`"
    ></div>
    
    <div class="relative z-10">
      <div class="text-4xl mb-4">{{ icon }}</div>
      <h3 class="text-xl font-bold mb-3 text-white">{{ title }}</h3>
      <p class="text-gray-400 text-sm leading-relaxed">{{ skills }}</p>
    </div>
    
    <!-- Shine Effect -->
    <div class="absolute inset-0 opacity-0 group-hover:opacity-100 transition-opacity duration-500">
      <div class="absolute inset-0 bg-gradient-to-r from-transparent via-white to-transparent transform -skew-x-12 translate-x-[-200%] group-hover:translate-x-[200%] transition-transform duration-1000"></div>
    </div>
  </div>
</template>

<script setup>
import { gsap } from 'gsap'

defineProps({
  title: String,
  icon: String,
  skills: String,
  color: String
})

const handleHover = (e) => {
  gsap.to(e.currentTarget, {
    rotationY: 5,
    rotationX: 5,
    duration: 0.3,
    ease: 'power2.out'
  })
  
  e.currentTarget.addEventListener('mouseleave', () => {
    gsap.to(e.currentTarget, {
      rotationY: 0,
      rotationX: 0,
      duration: 0.3,
      ease: 'power2.out'
    })
  }, { once: true })
}
</script>

<style scoped>
.skill-card {
  transform-style: preserve-3d;
}
</style>

