<template>
  <section class="relative min-h-screen flex items-center justify-center overflow-hidden">
    <!-- Animated Background -->
    <div class="absolute inset-0 overflow-hidden">
      <div class="absolute top-1/4 left-1/4 w-96 h-96 bg-purple-500 rounded-full mix-blend-screen opacity-20 blur-3xl animate-float"></div>
      <div class="absolute bottom-1/4 right-1/4 w-96 h-96 bg-cyan-500 rounded-full mix-blend-screen opacity-20 blur-3xl animate-float" style="animation-delay: 2s;"></div>
      <div class="absolute top-1/2 left-1/2 w-96 h-96 bg-pink-500 rounded-full mix-blend-screen opacity-20 blur-3xl animate-float" style="animation-delay: 4s;"></div>
    </div>
    
    <!-- 3D Cube Container -->
    <div ref="cubeContainer" class="absolute right-4 md:right-10 top-1/2 transform -translate-y-1/2 hidden lg:block">
      <div class="cube-wrapper">
        <div class="cube">
          <div class="cube-face cube-front"></div>
          <div class="cube-face cube-back"></div>
          <div class="cube-face cube-right"></div>
          <div class="cube-face cube-left"></div>
          <div class="cube-face cube-top"></div>
          <div class="cube-face cube-bottom"></div>
        </div>
      </div>
    </div>
    
    <!-- Main Content -->
    <div class="relative z-10 container mx-auto px-4 sm:px-6 py-12 sm:py-20 text-center">
      <div class="max-w-4xl mx-auto">
        <!-- Greeting -->
        <div class="mb-4 sm:mb-6 animate-fade-in">
          <span class="text-lg sm:text-xl md:text-2xl font-light text-gray-400">Hello, I'm</span>
        </div>
        
        <!-- Name -->
        <h1 class="text-4xl sm:text-5xl md:text-7xl lg:text-8xl font-black mb-4 sm:mb-6 animate-slide-up">
          <span class="gradient-text block">Mohammed Shafeeq</span>
          <span class="gradient-text block">NT</span>
        </h1>
        
        <!-- Tagline -->
        <p class="text-base sm:text-xl md:text-2xl lg:text-3xl font-light text-gray-300 mb-6 sm:mb-8 px-4 animate-slide-up" style="animation-delay: 0.2s;">
          <span class="gradient-text font-semibold">Sr. Software Engineer</span>
          <span class="text-gray-400 hidden sm:inline"> building scalable solutions with</span>
          <span class="text-gray-400 sm:hidden block mt-2">Building with</span>
          <span class="gradient-text font-semibold"> .NET Core</span>,
          <span class="gradient-text font-semibold"> Vue.js</span> &amp;
          <span class="gradient-text font-semibold"> AI</span>
        </p>
        
        <!-- Description -->
        <p class="text-sm sm:text-lg md:text-xl text-gray-400 max-w-2xl mx-auto mb-8 sm:mb-12 px-4 animate-slide-up" style="animation-delay: 0.4s;">
          Experienced Senior Software Engineer with a strong foundation in problem-solving, analytical thinking, 
          and technology integration. Delivering high-quality full-stack solutions with AI-powered features.
        </p>
        
        <!-- CTA Buttons -->
        <div class="flex flex-col sm:flex-row flex-wrap gap-4 sm:gap-6 justify-center px-4 animate-slide-up" style="animation-delay: 0.6s;">
          <a href="#projects" class="cta-button primary group text-sm sm:text-base">
            <span>View My Work</span>
            <svg class="w-4 h-4 sm:w-5 sm:h-5 group-hover:translate-x-1 transition-transform" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M17 8l4 4m0 0l-4 4m4-4H3" />
            </svg>
          </a>
          <a href="#contact" class="cta-button secondary group text-sm sm:text-base">
            <span>Get In Touch</span>
            <svg class="w-4 h-4 sm:w-5 sm:h-5 group-hover:scale-110 transition-transform" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M3 8l7.89 5.26a2 2 0 002.22 0L21 8M5 19h14a2 2 0 002-2V7a2 2 0 00-2-2H5a2 2 0 00-2 2v10a2 2 0 002 2z" />
            </svg>
          </a>
          <a href="/Mohammed-Shafeeq-NT-Resume.pdf" download class="cta-button resume group text-sm sm:text-base">
            <span>Download Resume</span>
            <svg class="w-4 h-4 sm:w-5 sm:h-5 group-hover:translate-y-1 transition-transform" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 10v6m0 0l-3-3m3 3l3-3m2 8H7a2 2 0 01-2-2V5a2 2 0 012-2h5.586a1 1 0 01.707.293l5.414 5.414a1 1 0 01.293.707V19a2 2 0 01-2 2z" />
            </svg>
          </a>
        </div>
        
        <!-- Scroll Indicator -->
        <div class="absolute bottom-4 sm:bottom-10 left-1/2 transform -translate-x-1/2 animate-bounce hidden sm:block">
          <div class="w-6 h-10 border-2 border-gray-500 rounded-full flex justify-center">
            <div class="w-1 h-3 bg-gradient-to-b from-pink-500 to-cyan-500 rounded-full mt-2"></div>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup>
import { ref, onMounted } from 'vue'
import { gsap } from 'gsap'

const cubeContainer = ref(null)

onMounted(() => {
  // 3D Cube Animation
  if (cubeContainer.value) {
    gsap.to('.cube', {
      rotationY: 360,
      rotationX: 360,
      duration: 20,
      repeat: -1,
      ease: 'none'
    })
  }
})
</script>

<style scoped>
@keyframes fade-in {
  from {
    opacity: 0;
  }
  to {
    opacity: 1;
  }
}

@keyframes slide-up {
  from {
    opacity: 0;
    transform: translateY(30px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

.animate-fade-in {
  animation: fade-in 1s ease-out;
}

.animate-slide-up {
  animation: slide-up 0.8s ease-out both;
}

/* 3D Cube */
.cube-wrapper {
  perspective: 1000px;
  width: 200px;
  height: 200px;
}

.cube {
  width: 100%;
  height: 100%;
  position: relative;
  transform-style: preserve-3d;
}

.cube-face {
  position: absolute;
  width: 200px;
  height: 200px;
  border: 2px solid;
  border-image: linear-gradient(135deg, #ff0080, #00ff80, #0080ff) 1;
  background: rgba(255, 255, 255, 0.05);
  backdrop-filter: blur(10px);
}

.cube-front {
  transform: rotateY(0deg) translateZ(100px);
}

.cube-back {
  transform: rotateY(180deg) translateZ(100px);
}

.cube-right {
  transform: rotateY(90deg) translateZ(100px);
}

.cube-left {
  transform: rotateY(-90deg) translateZ(100px);
}

.cube-top {
  transform: rotateX(90deg) translateZ(100px);
}

.cube-bottom {
  transform: rotateX(-90deg) translateZ(100px);
}

/* CTA Buttons */
.cta-button {
  @apply px-6 sm:px-8 py-3 sm:py-4 rounded-full font-semibold flex items-center justify-center gap-2 sm:gap-3 transition-all duration-300 relative overflow-hidden;
}

.cta-button.primary {
  @apply bg-gradient-to-r from-pink-500 to-cyan-500 text-white;
  box-shadow: 0 0 30px rgba(255, 0, 128, 0.5);
}

.cta-button.primary:hover {
  transform: translateY(-3px);
  box-shadow: 0 0 40px rgba(0, 255, 128, 0.6);
}

.cta-button.secondary {
  @apply border-2 border-gray-500 text-gray-300 hover:border-cyan-500 hover:text-white;
  background: rgba(255, 255, 255, 0.05);
  backdrop-filter: blur(10px);
}

.cta-button.secondary:hover {
  transform: translateY(-3px);
  background: rgba(255, 255, 255, 0.1);
}

.cta-button.resume {
  @apply border-2 border-cyan-500 text-cyan-400 hover:bg-cyan-500 hover:text-white;
  background: rgba(6, 182, 212, 0.1);
  backdrop-filter: blur(10px);
}

.cta-button.resume:hover {
  transform: translateY(-3px);
  box-shadow: 0 0 30px rgba(6, 182, 212, 0.5);
}
</style>

