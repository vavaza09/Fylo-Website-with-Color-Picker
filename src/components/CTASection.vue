<template>
  <section class="px-6 py-16">
    <div class="max-w-2xl mx-auto rounded-xl p-10 text-center shadow-2xl"
      :class="isDark ? 'bg-[#1d2230]' : 'bg-gray-100'">
      <h2 class="font-bold text-2xl md:text-3xl mb-4">Get early access today</h2>
      <p class="text-sm opacity-75 mb-8 max-w-md mx-auto leading-relaxed">
        It only takes a minute to sign up and our free starter tier is extremely generous. If you have any questions, our support team would be happy to help you.
      </p>

      <form @submit.prevent class="flex flex-col md:flex-row gap-4">
        <input
          v-model="email"
          type="email"
          placeholder="email@example.com"
          class="flex-1 rounded-full px-6 py-3 text-gray-800 text-sm outline-none focus:ring-2 focus:ring-cyan-400"
          aria-label="Email address"
        />
        <button type="submit" class="btn-primary whitespace-nowrap">Get Started For Free</button>
      </form>
    </div>
  </section>
</template>

<script setup>
import { ref } from 'vue'
defineProps({ isDark: Boolean })
const email = ref('')
</script>
