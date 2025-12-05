<template>
  <div ref="sparklerContainer" class="fixed inset-0 pointer-events-none z-50"></div>
</template>

<script setup>
import { ref, onMounted, onUnmounted } from 'vue'

const sparklerContainer = ref(null)
let sparkles = []
let animationId = null

const createSparkle = (x, y) => {
  if (!sparklerContainer.value) return
  
  const sparkle = document.createElement('div')
  sparkle.className = 'sparkle'
  
  const hue = Math.random() * 360
  const size = Math.random() * 4 + 2
  const angle = Math.random() * Math.PI * 2
  const velocity = Math.random() * 3 + 1
  
  sparkle.style.left = x + 'px'
  sparkle.style.top = y + 'px'
  sparkle.style.width = size + 'px'
  sparkle.style.height = size + 'px'
  sparkle.style.background = `hsl(${hue}, 100%, 70%)`
  sparkle.style.boxShadow = `0 0 ${size * 2}px hsl(${hue}, 100%, 70%)`
  
  sparklerContainer.value.appendChild(sparkle)
  
  const sparkleData = {
    element: sparkle,
    x,
    y,
    vx: Math.cos(angle) * velocity,
    vy: Math.sin(angle) * velocity,
    opacity: 1,
    size,
    hue
  }
  
  sparkles.push(sparkleData)
  
  // Remove after animation
  setTimeout(() => {
    sparkles = sparkles.filter(s => s !== sparkleData)
    sparkle.remove()
  }, 1000)
}

const animateSparkles = () => {
  sparkles.forEach(sparkle => {
    sparkle.x += sparkle.vx
    sparkle.y += sparkle.vy
    sparkle.opacity -= 0.02
    sparkle.vx *= 0.98
    sparkle.vy *= 0.98
    
    if (sparkle.opacity > 0) {
      sparkle.element.style.left = sparkle.x + 'px'
      sparkle.element.style.top = sparkle.y + 'px'
      sparkle.element.style.opacity = sparkle.opacity
      sparkle.element.style.transform = `scale(${sparkle.opacity})`
    }
  })
  
  animationId = requestAnimationFrame(animateSparkles)
}

const handleClick = (e) => {
  // Create sparkler burst on click
  for (let i = 0; i < 20; i++) {
    setTimeout(() => {
      createSparkle(e.clientX, e.clientY)
    }, i * 10)
  }
}

onMounted(() => {
  if (sparklerContainer.value) {
    animateSparkles()
    window.addEventListener('click', handleClick)
  }
})

onUnmounted(() => {
  window.removeEventListener('click', handleClick)
  if (animationId) {
    cancelAnimationFrame(animationId)
  }
  sparkles.forEach(sparkle => sparkle.element.remove())
})
</script>

<style scoped>
.sparkle {
  position: fixed;
  border-radius: 50%;
  pointer-events: none;
  z-index: 9999;
  transition: opacity 0.1s ease-out, transform 0.1s ease-out;
}
</style>

