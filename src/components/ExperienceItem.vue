<template>
  <div ref="itemRef" class="relative pl-0 md:pl-20 experience-item">
    <!-- Timeline Dot -->
    <div class="absolute left-6 md:left-6 top-6 w-4 h-4 rounded-full bg-gradient-to-br from-pink-500 to-cyan-500 shadow-lg shadow-pink-500/50 z-10 hidden md:block">
      <div class="absolute inset-0 rounded-full bg-gradient-to-br from-pink-500 to-cyan-500 animate-ping opacity-75"></div>
    </div>
    
    <!-- Content Card -->
    <div class="glass-effect rounded-2xl p-6 md:p-8 backdrop-blur-xl hover:scale-105 transition-all duration-300 group relative overflow-hidden">
      <!-- Gradient Overlay -->
      <div class="absolute inset-0 bg-gradient-to-br from-pink-500/10 to-cyan-500/10 opacity-0 group-hover:opacity-100 transition-opacity duration-300"></div>
      
      <div class="relative z-10">
        <div class="flex flex-col md:flex-row md:items-center md:justify-between mb-4">
          <div>
            <h3 class="text-2xl font-bold text-white mb-1">{{ experience.title }}</h3>
            <p class="text-cyan-400 font-semibold">{{ experience.company }}</p>
          </div>
          <span class="text-gray-400 text-sm md:text-base mt-2 md:mt-0">{{ experience.period }}</span>
        </div>
        
        <ul class="space-y-2 mb-6">
          <li 
            v-for="(desc, idx) in experience.description" 
            :key="idx"
            class="text-gray-300 text-sm md:text-base flex items-start"
          >
            <span class="text-cyan-400 mr-2">▸</span>
            <span>{{ desc }}</span>
          </li>
        </ul>
        
        <!-- Technologies -->
        <div class="flex flex-wrap gap-2">
          <span 
            v-for="tech in experience.technologies"
            :key="tech"
            class="px-3 py-1 rounded-full text-xs bg-white/10 text-gray-300 border border-white/20 hover:bg-gradient-to-r hover:from-pink-500 hover:to-cyan-500 hover:text-white hover:border-transparent transition-all duration-300"
          >
            {{ tech }}
          </span>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, onMounted } from 'vue'
import { gsap } from 'gsap'
import { ScrollTrigger } from 'gsap/ScrollTrigger'

if (typeof window !== 'undefined') {
  gsap.registerPlugin(ScrollTrigger)
}

const props = defineProps({
  experience: Object,
  index: Number
})

const itemRef = ref(null)

onMounted(() => {
  if (itemRef.value) {
    gsap.from(itemRef.value, {
      opacity: 0,
      x: -50,
      duration: 0.8,
      scrollTrigger: {
        trigger: itemRef.value,
        start: 'top 80%',
        toggleActions: 'play none none none',
      },
    })
  }
})
</script>

