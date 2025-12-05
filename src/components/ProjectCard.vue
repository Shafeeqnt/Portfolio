<template>
  <div 
    ref="cardRef"
    class="project-card glass-effect rounded-2xl overflow-hidden backdrop-blur-xl hover:scale-105 transition-all duration-300 group relative cursor-pointer"
    @mouseenter="handleHover"
  >
    <!-- Gradient Overlay -->
    <div 
      class="absolute inset-0 opacity-0 group-hover:opacity-20 transition-opacity duration-300"
      :class="`bg-gradient-to-br ${project.gradient}`"
    ></div>
    
    <!-- Project Image/Icon Area -->
    <div 
      class="h-48 md:h-56 relative overflow-hidden"
      :class="`bg-gradient-to-br ${project.gradient}`"
    >
      <!-- Project Image -->
      <img 
        v-if="project.image"
        :src="project.image" 
        :alt="project.title"
        class="w-full h-full object-cover transition-transform duration-700 group-hover:scale-110"
        @error="handleImageError"
      />
      <!-- Fallback Icon -->
      <div v-else class="absolute inset-0 flex items-center justify-center">
        <div class="text-4xl md:text-6xl opacity-30">🚀</div>
      </div>
      <!-- Overlay with gradient -->
      <div class="absolute inset-0 bg-gradient-to-t from-black/80 via-black/40 to-transparent group-hover:from-black/60 transition-colors duration-300"></div>
      <!-- Spectrum border effect -->
      <div class="absolute inset-0 border-2 border-transparent bg-gradient-to-r from-pink-500 via-cyan-500 to-blue-500 opacity-0 group-hover:opacity-100 transition-opacity duration-500 -z-10 blur-sm"></div>
    </div>
    
    <!-- Content -->
    <div class="p-6 relative z-10">
      <h3 class="text-2xl font-bold text-white mb-3">{{ project.title }}</h3>
      <p class="text-gray-300 text-sm mb-4 leading-relaxed">{{ project.description }}</p>
      
      <!-- Highlights -->
      <ul class="space-y-1 mb-6">
        <li 
          v-for="(highlight, idx) in project.highlights"
          :key="idx"
          class="text-gray-400 text-xs flex items-center"
        >
          <span class="text-cyan-400 mr-2">✓</span>
          {{ highlight }}
        </li>
      </ul>
      
      <!-- Technologies -->
      <div class="flex flex-wrap gap-2">
        <span 
          v-for="tech in project.technologies"
          :key="tech"
          class="px-2 py-1 rounded text-xs bg-white/10 text-gray-300 border border-white/20 hover:bg-white/20 transition-colors duration-300"
        >
          {{ tech }}
        </span>
      </div>
    </div>
    
    <!-- Hover Glow Effect -->
    <div 
      class="absolute inset-0 opacity-0 group-hover:opacity-100 transition-opacity duration-300 pointer-events-none"
      :class="`bg-gradient-to-br ${project.gradient}`"
      style="filter: blur(40px); z-index: -1;"
    ></div>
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
  project: Object,
  index: Number
})

const cardRef = ref(null)

const handleImageError = (e) => {
  e.target.style.display = 'none'
}

const handleHover = (e) => {
  gsap.to(e.currentTarget, {
    y: -10,
    duration: 0.3,
    ease: 'power2.out'
  })
  
  e.currentTarget.addEventListener('mouseleave', () => {
    gsap.to(e.currentTarget, {
      y: 0,
      duration: 0.3,
      ease: 'power2.out'
    })
  }, { once: true })
}

onMounted(() => {
  if (cardRef.value) {
    gsap.from(cardRef.value, {
      opacity: 0,
      y: 50,
      duration: 0.8,
      delay: props.index * 0.1,
      scrollTrigger: {
        trigger: cardRef.value,
        start: 'top 80%',
        toggleActions: 'play none none none',
      },
    })
  }
})
</script>

