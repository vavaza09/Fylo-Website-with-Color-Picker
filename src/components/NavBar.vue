<template>
  <nav class="flex items-center justify-between px-6 md:px-16 py-10">
    <img :src="isDark ? '/images/logo-dark-mode.svg' : '/images/logo-light-mode.svg'" alt="Fylo logo" class="w-24 md:w-36" />

    <ul class="flex items-center gap-6 md:gap-12 text-sm md:text-base">
      <li><a class="nav-link" href="#">Features</a></li>
      <li><a class="nav-link" href="#">FAQ</a></li>
      <li><a class="nav-link" href="#">Contact Us</a></li>
      <li>
        <button @click="$emit('toggle-dark')" aria-label="Toggle dark mode"
          class="w-8 h-8 rounded-full border-2 flex items-center justify-center hover:border-cyan-400 transition-colors"
          :class="isDark ? 'border-gray-400' : 'border-gray-600'">
          <span v-if="isDark">☀️</span>
          <span v-else>🌙</span>
        </button>
      </li>
    </ul>
  </nav>
</template>

<script setup>
defineProps({ isDark: Boolean })
defineEmits(['toggle-dark'])
</script>
