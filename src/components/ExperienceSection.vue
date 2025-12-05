<template>
  <section id="experience" class="relative py-20 lg:py-32 overflow-hidden">
    <div class="container mx-auto px-6">
      <div class="max-w-4xl mx-auto">
        <!-- Section Header -->
        <div class="text-center mb-16">
          <h2 class="text-4xl md:text-5xl lg:text-6xl font-black mb-4">
            <span class="gradient-text">Experience</span>
          </h2>
          <div class="w-24 h-1 bg-gradient-to-r from-pink-500 to-cyan-500 mx-auto"></div>
        </div>
        
        <!-- Timeline -->
        <div class="relative">
          <!-- Timeline Line -->
          <div class="absolute left-8 top-0 bottom-0 w-0.5 bg-gradient-to-b from-pink-500 via-cyan-500 to-blue-500 hidden md:block"></div>
          
          <!-- Experience Items -->
          <div class="space-y-12">
            <ExperienceItem
              v-for="(exp, index) in experiences"
              :key="index"
              :experience="exp"
              :index="index"
            />
          </div>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup>
import { ref } from 'vue'
import ExperienceItem from './ExperienceItem.vue'

const experiences = ref([
  {
    title: 'Senior Software Engineer',
    company: 'PanApps Inc',
    period: '2022 - Present',
    description: [
      'Delivered full-stack solutions using Vue.js, HTML/CSS, and .NET Core, ensuring high-performance and clean, scalable architecture',
      'Contributed to architectural design, coding standards, and system-level planning for scalable applications',
      'Built reusable components/modules to speed up development and improve maintainability across projects',
      'Enhanced code quality through unit testing and early defect detection, reducing production issues',
      'Led end-to-end feature development from requirements to deployment, aligned with business objectives',
      'Mentored developers and ensured adherence to architectural and coding best practices',
      'Developed AI-driven tools, including LLM-based assistants, RAG systems, and internal automation utilities'
    ],
    technologies: ['Vue.js', '.NET Core', 'MySQL', 'REST API', 'RAG', 'LLM', 'Jest/xUnit', 'GitLab/GitHub']
  },
  {
    title: 'Associate Software Engineer',
    company: 'PanApps Inc',
    period: '2022',
    description: [
      'Worked on building responsive web applications with Vue.js and modern JavaScript frameworks',
      'Developed and maintained backend services using ASP.NET Core',
      'Designed and optimized database schemas for high-performance applications',
      'Collaborated with cross-functional teams to deliver user-focused solutions',
      'Participated in code reviews and quality assurance processes'
    ],
    technologies: ['Vue.js', '.NET Core', 'MySQL', 'JavaScript', 'HTML/CSS', 'Bootstrap']
  },
  {
    title: 'Intern',
    company: 'PanApps Inc',
    period: '2022',
    description: [
      'Learned and contributed to full-stack development projects',
      'Assisted in building frontend components using Vue.js',
      'Supported backend API development and database design',
      'Participated in team meetings and agile development processes'
    ],
    technologies: ['Vue.js', '.NET Core', 'MySQL', 'JavaScript']
  }
])
</script>

