<template>
  <section class="px-6 md:px-24 py-20"
    :class="isDark ? 'bg-[#181f2a]' : 'bg-gray-50'">
    <div class="max-w-5xl mx-auto flex flex-col md:flex-row items-center gap-12">
      <img src="/images/illustration-stay-productive.png" alt="Stay productive" class="w-full md:w-1/2" />

      <div class="md:w-1/2">
        <h2 class="font-bold text-2xl md:text-3xl leading-snug mb-6">
          Stay productive, wherever you are
        </h2>
        <p class="text-sm md:text-base opacity-75 leading-relaxed mb-4">
          Never let location be an issue when accessing your files. Fylo has you covered for all of your file storage needs.
        </p>
        <p class="text-sm md:text-base opacity-75 leading-relaxed mb-6">
          Securely share files and folders with friends, family and colleagues for live collaboration. No email attachments required.
        </p>
        <a href="#" class="flex items-center gap-2 text-cyan-400 border-b border-cyan-400 pb-1 w-fit hover:opacity-70 transition-opacity">
          See how Fylo works
          <img src="/images/icon-arrow.svg" alt="arrow" class="w-4" />
        </a>
      </div>
    </div>
  </section>
</template>

<script setup>
defineProps({ isDark: Boolean })
</script>
