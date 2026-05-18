<template>
  <section class="relative text-center px-6 pb-0 mt-6">
    <div class="absolute inset-x-0 bottom-0 h-40 bg-no-repeat bg-bottom bg-cover"
      :style="`background-image: url('/images/${isDark ? 'bg-curvy-dark-mode' : 'bg-curvy-light-mode'}.svg')`" />

    <img src="/images/illustration-intro.png" alt="Files illustration" class="mx-auto w-4/5 md:w-1/2 relative z-10 mb-4" />

    <div class="relative z-10 pb-32 md:pb-40">
      <h1 class="text-2xl md:text-4xl font-bold max-w-lg mx-auto leading-snug mb-6">
        All your files in one secure location, accessible anywhere.
      </h1>
      <p class="max-w-md mx-auto text-sm md:text-base mb-8 opacity-80">
        Fylo stores all your most important files in one secure location.
        Access them wherever you need, share and collaborate with friends, family, and co-workers.
      </p>
      <button class="btn-primary">Get Started</button>
    </div>
  </section>
</template>

<script setup>
defineProps({ isDark: Boolean })
</script>
