<template>
  <section id="projects" class="relative py-20 lg:py-32 overflow-hidden">
    <!-- Background Effects -->
    <div class="absolute inset-0 overflow-hidden pointer-events-none">
      <div class="absolute top-1/4 right-1/4 w-96 h-96 bg-purple-500 rounded-full opacity-10 blur-3xl"></div>
      <div class="absolute bottom-1/4 left-1/4 w-96 h-96 bg-cyan-500 rounded-full opacity-10 blur-3xl"></div>
    </div>
    
    <div class="container mx-auto px-6 relative z-10">
      <div class="max-w-6xl mx-auto">
        <!-- Section Header -->
        <div class="text-center mb-16">
          <h2 class="text-4xl md:text-5xl lg:text-6xl font-black mb-4">
            <span class="gradient-text">Featured Projects</span>
          </h2>
          <div class="w-24 h-1 bg-gradient-to-r from-pink-500 to-cyan-500 mx-auto"></div>
          <p class="text-gray-400 mt-6 max-w-2xl mx-auto">
            A selection of projects showcasing my expertise in full-stack development and AI integration
          </p>
        </div>
        
        <!-- Projects Grid -->
        <div class="grid md:grid-cols-2 gap-8">
          <ProjectCard
            v-for="(project, index) in projects"
            :key="index"
            :project="project"
            :index="index"
          />
        </div>
      </div>
    </div>
  </section>
</template>

<script setup>
import { ref } from 'vue'
import ProjectCard from './ProjectCard.vue'

const projects = ref([
  {
    title: 'Enterprise SaaS Platform',
    description: 'Full-stack SaaS application with subscription management, payment integration, and advanced analytics. Built with .NET Core backend and Vue.js frontend.',
    technologies: ['.NET Core', 'Vue.js', 'MySQL', 'REST APIs', 'Microservices', 'Docker'],
    highlights: [
      'Scalable microservices architecture',
      'Real-time analytics dashboard',
      'Payment system integration',
      'AI-powered recommendations'
    ],
    gradient: 'from-pink-500 to-rose-500'
  },
  {
    title: 'AI-Powered Content Platform',
    description: 'Content management system with RAG integration, vector database search, and LLM-powered content generation. Enhanced user experience with intelligent recommendations.',
    technologies: ['Vue.js', '.NET Core', 'Vector DB', 'RAG', 'LLM', 'OpenAI API'],
    highlights: [
      'RAG implementation for context-aware responses',
      'Vector database integration',
      'LLM-powered content generation',
      'Advanced search capabilities'
    ],
    gradient: 'from-cyan-500 to-blue-500'
  },
  {
    title: 'E-Commerce Microservices Platform',
    description: 'High-performance e-commerce platform with microservices architecture. Features include inventory management, order processing, and real-time notifications.',
    technologies: ['.NET Core', 'Vue.js', 'MySQL', 'Redis', 'RabbitMQ', 'Docker'],
    highlights: [
      'Microservices architecture',
      'Real-time inventory tracking',
      'Scalable order processing',
      'Performance optimization'
    ],
    gradient: 'from-purple-500 to-pink-500'
  },
  {
    title: 'Real-Time Analytics Dashboard',
    description: 'Interactive analytics dashboard with real-time data visualization. Built with Vue.js for dynamic UI and .NET Core for high-performance data processing.',
    technologies: ['Vue.js', '.NET Core', 'MySQL', 'WebSockets', 'Chart.js', 'TypeScript'],
    highlights: [
      'Real-time data updates',
      'Interactive visualizations',
      'Custom chart components',
      'Optimized queries'
    ],
    gradient: 'from-green-500 to-cyan-500'
  }
])
</script>

