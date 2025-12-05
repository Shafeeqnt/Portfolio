<template>
  <section id="skills" class="relative py-20 lg:py-32 overflow-hidden">
    <!-- Background Effects -->
    <div class="absolute inset-0 overflow-hidden pointer-events-none">
      <div class="absolute top-0 left-1/4 w-96 h-96 bg-purple-500 rounded-full opacity-10 blur-3xl"></div>
      <div class="absolute bottom-0 right-1/4 w-96 h-96 bg-cyan-500 rounded-full opacity-10 blur-3xl"></div>
    </div>
    
    <div class="container mx-auto px-6 relative z-10">
      <div class="max-w-6xl mx-auto">
        <!-- Section Header -->
        <div class="text-center mb-16">
          <h2 class="text-4xl md:text-5xl lg:text-6xl font-black mb-4">
            <span class="gradient-text">Core Skills</span>
          </h2>
          <div class="w-24 h-1 bg-gradient-to-r from-pink-500 to-cyan-500 mx-auto"></div>
          <p class="text-gray-400 mt-6 max-w-2xl mx-auto">
            Technologies and tools I use to bring ideas to life
          </p>
        </div>
        
        <!-- Skills Grid -->
        <div class="grid md:grid-cols-2 lg:grid-cols-3 gap-6">
          <!-- Full-Stack Development -->
          <SkillCard
            title="Full-Stack Development"
            icon="💻"
            skills="Vue.js (JavaScript/TypeScript), HTML, CSS, Bootstrap, .NET Core (API Development)"
            color="from-pink-500 to-rose-500"
          />
          
          <!-- Database & Backend -->
          <SkillCard
            title="Database & Backend"
            icon="🗄️"
            skills="MySQL, REST API design, Database optimization and performance tuning"
            color="from-cyan-500 to-blue-500"
          />
          
          <!-- Testing & Quality -->
          <SkillCard
            title="Testing & Quality Assurance"
            icon="✅"
            skills="Unit testing (Jest/xUnit), Manual testing, Code quality and review standards"
            color="from-purple-500 to-pink-500"
          />
          
          <!-- Version Control -->
          <SkillCard
            title="Version Control"
            icon="🔀"
            skills="GitLab, GitHub - Version control and collaborative development"
            color="from-green-500 to-cyan-500"
          />
          
          <!-- AI & Automation -->
          <SkillCard
            title="AI & Automation"
            icon="🤖"
            skills="Prompt engineering, Integrating LLMs (RAG, chatbots, automated tools), Local LLMs (Ollama, DeepSeek)"
            color="from-orange-500 to-pink-500"
          />
          
          <!-- Collaboration -->
          <SkillCard
            title="Team Collaboration"
            icon="👥"
            skills="Mentoring developers, Cross-functional teamwork, Agile methodologies, Code reviews"
            color="from-blue-500 to-purple-500"
          />
        </div>
        
        <!-- Technology Stack -->
        <div class="mt-20">
          <h3 class="text-3xl font-bold text-center mb-12 gradient-text">Technology Stack</h3>
          <div class="flex flex-wrap justify-center gap-4">
            <TechBadge v-for="tech in technologies" :key="tech" :name="tech" />
          </div>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup>
import { ref } from 'vue'
import SkillCard from './SkillCard.vue'
import TechBadge from './TechBadge.vue'

const technologies = ref([
  'Vue.js', 'JavaScript', 'TypeScript', '.NET Core', 'HTML', 'CSS', 'Bootstrap',
  'MySQL', 'REST API', 'Jest', 'xUnit', 'GitLab', 'GitHub',
  'RAG', 'LLM', 'Prompt Engineering', 'Ollama', 'DeepSeek'
])
</script>

