<script setup>
import { onMounted, onUnmounted, watch } from 'vue'
import { useNav } from '@slidev/client'
import configs from '#slidev/configs'

// Alleen voor de Ignite-deck: vanaf slide 2 elke 15 seconden automatisch door.
// De titelslide wacht op een handmatige druk op spatie.
const { go, currentPage, total } = useNav()
let timer

function restart() {
  clearTimeout(timer)
  if (currentPage.value > 1 && currentPage.value < total.value) {
    timer = setTimeout(() => go(currentPage.value + 1), 15000)
  }
}

onMounted(() => {
  if (!String(configs.title).includes('Ignite')) return
  document.documentElement.classList.add('ignite')
  restart()
  watch(currentPage, restart)
})

onUnmounted(() => clearTimeout(timer))
</script>

<template></template>
