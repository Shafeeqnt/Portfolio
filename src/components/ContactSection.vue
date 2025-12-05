<template>
  <section id="contact" class="relative py-20 lg:py-32 overflow-hidden">
    <div class="container mx-auto px-6">
      <div class="max-w-4xl mx-auto">
        <!-- Section Header -->
        <div class="text-center mb-16">
          <h2 class="text-4xl md:text-5xl lg:text-6xl font-black mb-4">
            <span class="gradient-text">Get In Touch</span>
          </h2>
          <div class="w-24 h-1 bg-gradient-to-r from-pink-500 to-cyan-500 mx-auto"></div>
          <p class="text-gray-400 mt-6 max-w-2xl mx-auto">
            I'm always open to connecting with teams who value strong engineering foundations, 
            innovation, and a problem-solving mindset.
          </p>
        </div>
        
        <!-- Contact Card -->
        <div class="glass-effect rounded-2xl p-8 md:p-12 backdrop-blur-xl relative overflow-hidden group">
          <!-- Animated Background -->
          <div class="absolute inset-0 bg-gradient-to-br from-pink-500/10 via-cyan-500/10 to-blue-500/10 opacity-0 group-hover:opacity-100 transition-opacity duration-500"></div>
          
          <div class="relative z-10">
            <div class="text-center mb-8">
              <p class="text-xl text-gray-300 mb-8">
                Whether you're looking for a <strong class="text-white">full-time role</strong> or 
                a <strong class="text-white">freelance project</strong>, I'd love to hear from you!
              </p>
            </div>
            
            <!-- Contact Options -->
            <div class="grid md:grid-cols-2 gap-6 mb-8">
              <ContactOption
                icon="📧"
                title="Email"
                value="nthshafeeq64@gmail.com"
                link="mailto:nthshafeeq64@gmail.com"
              />
              <ContactOption
                icon="📞"
                title="Phone"
                value="+91 8893777044"
                link="tel:+918893777044"
              />
              <ContactOption
                icon="💼"
                title="LinkedIn"
                value="Connect on LinkedIn"
                link="https://linkedin.com/in/shafeeq-nt-0a5a94233"
              />
              <ContactOption
                icon="🐙"
                title="GitHub"
                value="View my repositories"
                link="https://github.com/Shafeeqnt"
              />
            </div>
            
            <!-- CTA Buttons -->
            <div class="flex flex-wrap gap-4 justify-center">
              <a 
                href="mailto:nthshafeeq64@gmail.com"
                class="cta-button primary inline-flex items-center gap-3 group"
              >
                <span>Send a Message</span>
                <svg class="w-5 h-5 group-hover:translate-x-1 transition-transform" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                  <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M17 8l4 4m0 0l-4 4m4-4H3" />
                </svg>
              </a>
              <a 
                href="/Mohammed-Shafeeq-NT-Resume.pdf"
                download
                class="cta-button resume inline-flex items-center gap-3 group"
              >
                <span>Download Resume</span>
                <svg class="w-5 h-5 group-hover:translate-y-1 transition-transform" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                  <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 10v6m0 0l-3-3m3 3l3-3m2 8H7a2 2 0 01-2-2V5a2 2 0 012-2h5.586a1 1 0 01.707.293l5.414 5.414a1 1 0 01.293.707V19a2 2 0 01-2 2z" />
                </svg>
              </a>
            </div>
          </div>
        </div>
        
        <!-- Social Links -->
        <div class="flex justify-center gap-6 mt-12">
          <SocialLink 
            v-for="social in socialLinks"
            :key="social.name"
            :social="social"
          />
        </div>
      </div>
    </div>
  </section>
</template>

<script setup>
import { ref } from 'vue'
import ContactOption from './ContactOption.vue'
import SocialLink from './SocialLink.vue'

const socialLinks = ref([
  { name: 'LinkedIn', icon: '💼', url: 'https://linkedin.com/in/shafeeq-nt-0a5a94233' },
  { name: 'GitHub', icon: '🐙', url: 'https://github.com/Shafeeqnt' }
])
</script>

<style scoped>
.cta-button {
  @apply px-8 py-4 rounded-full font-semibold text-lg flex items-center gap-3 transition-all duration-300 relative overflow-hidden;
}

.cta-button.primary {
  @apply bg-gradient-to-r from-pink-500 to-cyan-500 text-white;
  box-shadow: 0 0 30px rgba(255, 0, 128, 0.5);
}

.cta-button.primary:hover {
  transform: translateY(-3px);
  box-shadow: 0 0 40px rgba(0, 255, 128, 0.6);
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

