<template>
  <a 
    :href="link"
    target="_blank"
    rel="noopener noreferrer"
    class="contact-option glass-effect rounded-xl p-6 backdrop-blur-xl hover:scale-105 transition-all duration-300 group relative overflow-hidden block"
  >
    <div class="relative z-10 flex items-center gap-4">
      <div class="text-4xl">{{ icon }}</div>
      <div>
        <h3 class="text-lg font-semibold text-white mb-1">{{ title }}</h3>
        <p class="text-gray-400 text-sm">{{ value }}</p>
      </div>
    </div>
    
    <!-- Hover Gradient -->
    <div class="absolute inset-0 bg-gradient-to-r from-pink-500/20 to-cyan-500/20 opacity-0 group-hover:opacity-100 transition-opacity duration-300"></div>
  </a>
</template>

<script setup>
defineProps({
  icon: String,
  title: String,
  value: String,
  link: String
})
</script>

