<template>
  <a 
    :href="social.url"
    target="_blank"
    rel="noopener noreferrer"
    class="social-link w-16 h-16 rounded-full glass-effect backdrop-blur-xl flex items-center justify-center text-2xl hover:scale-110 transition-all duration-300 group relative overflow-hidden"
  >
    <span class="relative z-10">{{ social.icon }}</span>
    
    <!-- Rotating Gradient Background -->
    <div class="absolute inset-0 bg-gradient-to-br from-pink-500 to-cyan-500 opacity-0 group-hover:opacity-100 transition-opacity duration-300 rounded-full"></div>
    
    <!-- Glow Effect -->
    <div class="absolute inset-0 rounded-full opacity-0 group-hover:opacity-50 blur-xl transition-opacity duration-300 bg-gradient-to-r from-pink-500 to-cyan-500"></div>
  </a>
</template>

<script setup>
defineProps({
  social: Object
})
</script>

