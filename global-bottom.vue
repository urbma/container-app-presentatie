<script setup>
import { onMounted, onUnmounted } from 'vue'
import { useNav } from '@slidev/client'
import configs from '#slidev/configs'

// Alleen voor de Ignite-deck: elke 15 seconden automatisch naar de volgende slide
const { go, currentPage, total } = useNav()
let timer

onMounted(() => {
  if (!String(configs.title).includes('Ignite')) return
  document.documentElement.classList.add('ignite')
  timer = setInterval(() => {
    if (currentPage.value >= total.value) clearInterval(timer)
    else go(currentPage.value + 1)
  }, 15000)
})

onUnmounted(() => clearInterval(timer))
</script>

<template></template>
