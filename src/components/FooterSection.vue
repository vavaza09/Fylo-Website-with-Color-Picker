<template>
  <footer class="px-6 md:px-24 py-16" :class="isDark ? 'bg-[#0b1523]' : 'bg-gray-800 text-white'">
    <img src="/images/logo-dark-mode.svg" alt="Fylo logo" class="mb-10 w-32" />

    <div class="grid grid-cols-1 md:grid-cols-4 gap-10 text-sm">
      <div class="md:col-span-1 flex flex-col gap-4">
        <div class="flex items-start gap-4">
          <img src="/images/icon-location.svg" alt="" class="w-5 mt-1 shrink-0" />
          <p class="opacity-75 leading-relaxed">Lorem ipsum dolor sit amet, consectetur adipiscing elit, sed do eiusmod tempor</p>
        </div>
      </div>

      <div class="flex flex-col gap-3">
        <div class="flex items-center gap-4">
          <img src="/images/icon-phone.svg" alt="" class="w-4" />
          <span class="opacity-75">+1-543-123-4567</span>
        </div>
        <div class="flex items-center gap-4">
          <img src="/images/icon-email.svg" alt="" class="w-4" />
          <span class="opacity-75">example@fylo.com</span>
        </div>
      </div>

      <div class="flex flex-col gap-3 opacity-75">
        <a href="#" class="hover:text-cyan-400 transition-colors">About</a>
        <a href="#" class="hover:text-cyan-400 transition-colors">Jobs</a>
        <a href="#" class="hover:text-cyan-400 transition-colors">Press</a>
        <a href="#" class="hover:text-cyan-400 transition-colors">Blog</a>
      </div>

      <div class="flex flex-col gap-3 opacity-75">
        <a href="#" class="hover:text-cyan-400 transition-colors">Contact Us</a>
        <a href="#" class="hover:text-cyan-400 transition-colors">Terms</a>
        <a href="#" class="hover:text-cyan-400 transition-colors">Privacy</a>
      </div>
    </div>

    <div class="flex gap-4 mt-10 justify-start md:justify-end">
      <a href="#" aria-label="Facebook" class="w-8 h-8 rounded-full border border-white flex items-center justify-center hover:border-cyan-400 hover:text-cyan-400 transition-colors">
        <img src="/images/facebook.svg" alt="Facebook" class="w-4" />
      </a>
      <a href="#" aria-label="Twitter" class="w-8 h-8 rounded-full border border-white flex items-center justify-center hover:border-cyan-400 hover:text-cyan-400 transition-colors">
        <img src="/images/twitter.svg" alt="Twitter" class="w-4" />
      </a>
      <a href="#" aria-label="Instagram" class="w-8 h-8 rounded-full border border-white flex items-center justify-center hover:border-cyan-400 hover:text-cyan-400 transition-colors">
        <img src="/images/instagram.svg" alt="Instagram" class="w-4" />
      </a>
    </div>
  </footer>
</template>

<script setup>
defineProps({ isDark: Boolean })
</script>
