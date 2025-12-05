<template>
  <section id="about" class="relative py-20 lg:py-32 overflow-hidden">
    <div class="container mx-auto px-6">
      <div class="max-w-6xl mx-auto">
        <!-- Section Header -->
        <div class="text-center mb-16">
          <h2 class="text-4xl md:text-5xl lg:text-6xl font-black mb-4">
            <span class="gradient-text">About Me</span>
          </h2>
          <div class="w-24 h-1 bg-gradient-to-r from-pink-500 to-cyan-500 mx-auto"></div>
        </div>
        
        <div class="grid lg:grid-cols-2 gap-12 items-center">
          <!-- Left: Image/Animation -->
          <div class="relative">
            <div class="relative z-10 glass-effect rounded-2xl p-4 md:p-8 backdrop-blur-xl transform hover:scale-105 transition-all duration-500 group">
              <div class="aspect-square rounded-lg overflow-hidden relative">
                <!-- Gradient Placeholder -->
                <div class="absolute inset-0 bg-gradient-to-br from-pink-500/20 via-cyan-500/20 to-blue-500/20 animate-gradient">
                  <div class="absolute inset-0 flex items-center justify-center">
                    <div class="text-4xl md:text-6xl">👨‍💻</div>
                  </div>
                </div>
                <!-- Animated Border Glow -->
                <div class="absolute inset-0 rounded-lg border-2 border-transparent bg-gradient-to-r from-pink-500 via-cyan-500 to-blue-500 opacity-0 group-hover:opacity-100 transition-opacity duration-500 -z-10 blur-sm"></div>
              </div>
              <!-- Spectrum Glow Effect -->
              <div class="absolute -inset-1 bg-gradient-to-r from-pink-500 via-cyan-500 to-blue-500 rounded-lg opacity-0 group-hover:opacity-20 blur-xl transition-opacity duration-500"></div>
            </div>
            <!-- Floating Elements -->
            <div class="absolute -top-4 -right-4 w-20 h-20 md:w-24 md:h-24 bg-gradient-to-br from-pink-500 to-cyan-500 rounded-full opacity-20 blur-xl animate-float"></div>
            <div class="absolute -bottom-4 -left-4 w-24 h-24 md:w-32 md:h-32 bg-gradient-to-br from-cyan-500 to-blue-500 rounded-full opacity-20 blur-xl animate-float" style="animation-delay: 2s;"></div>
          </div>
          
          <!-- Right: Content -->
          <div class="space-y-6">
            <div class="glass-effect rounded-2xl p-6 backdrop-blur-xl hover:scale-105 transition-transform duration-300">
              <h3 class="text-2xl font-bold mb-4 gradient-text">Who I Am</h3>
              <p class="text-gray-300 leading-relaxed">
                I'm <strong class="text-white">Mohammed Shafeeq NT</strong>, a <strong class="text-white">Sr. Software Engineer</strong> with a strong foundation in 
                problem-solving, analytical thinking, and technology integration. I have successfully developed high-quality 
                websites and contributed to architectural decisions within my team. Currently working at <strong class="text-white">PanApps Inc</strong> 
                since 2022, progressing from Intern to Associate Software Engineer to Senior Software Engineer.
              </p>
            </div>
            
            <div class="glass-effect rounded-2xl p-6 backdrop-blur-xl hover:scale-105 transition-transform duration-300">
              <h3 class="text-2xl font-bold mb-4 gradient-text">What I Do</h3>
              <p class="text-gray-300 leading-relaxed mb-4">
                I deliver <strong class="text-white">full-stack solutions</strong> using Vue.js, HTML/CSS, and .NET Core, ensuring 
                high-performance and clean, scalable architecture. I contribute to architectural design, coding standards, and 
                system-level planning for scalable applications. I build reusable components/modules to speed up development 
                and improve maintainability across projects.
              </p>
              <p class="text-gray-300 leading-relaxed">
                I've developed <strong class="text-white">AI-driven tools</strong>, including LLM-based assistants, RAG systems, 
                and internal automation utilities. I work closely with QA, product teams, and stakeholders to deliver stable, 
                user-focused releases.
              </p>
            </div>
            
            <!-- Stats -->
            <div class="grid grid-cols-3 gap-4">
              <div class="glass-effect rounded-xl p-4 text-center backdrop-blur-xl hover:scale-110 transition-transform duration-300">
                <div class="text-3xl font-bold gradient-text">3+</div>
                <div class="text-sm text-gray-400 mt-1">Years Experience</div>
              </div>
              <div class="glass-effect rounded-xl p-4 text-center backdrop-blur-xl hover:scale-110 transition-transform duration-300">
                <div class="text-3xl font-bold gradient-text">50+</div>
                <div class="text-sm text-gray-400 mt-1">Projects</div>
              </div>
              <div class="glass-effect rounded-xl p-4 text-center backdrop-blur-xl hover:scale-110 transition-transform duration-300">
                <div class="text-3xl font-bold gradient-text">100%</div>
                <div class="text-sm text-gray-400 mt-1">Dedication</div>
              </div>
            </div>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup>
import { onMounted } from 'vue'
import { gsap } from 'gsap'
import { ScrollTrigger } from 'gsap/ScrollTrigger'

if (typeof window !== 'undefined') {
  gsap.registerPlugin(ScrollTrigger)
}


onMounted(() => {
  gsap.utils.toArray('.glass-effect').forEach((el, i) => {
    gsap.from(el, {
      opacity: 0,
      y: 50,
      duration: 0.8,
      delay: i * 0.2,
      scrollTrigger: {
        trigger: el,
        start: 'top 80%',
        toggleActions: 'play none none none',
      },
    })
  })
})
</script>


