<template>
  <footer class="relative py-12 border-t border-gray-800">
    <div class="container mx-auto px-6">
      <div class="max-w-6xl mx-auto">
        <div class="text-center">
          <p class="text-gray-400 mb-4">
            © {{ currentYear }} Mohammed Shafeeq NT. All rights reserved.
          </p>
          <p class="text-gray-500 text-sm">
            Built with <span class="text-pink-500">❤️</span> using Vue.js 3, Tailwind CSS, and Three.js
          </p>
        </div>
      </div>
    </div>
  </footer>
</template>

<script setup>
import { computed } from 'vue'

const currentYear = computed(() => new Date().getFullYear())
</script>

