<template>
  <section class="px-6 md:px-24 py-20">
    <div class="max-w-3xl mx-auto">
      <h2 class="font-bold text-2xl md:text-3xl text-center mb-8">Frequently Asked Questions</h2>
      <p class="text-center text-sm opacity-75 mb-10">
        Here are some of our FAQs. If you have any other questions you'd like answered please feel free to contact us.
      </p>

      <FAQItem
        v-for="(faq, i) in faqs"
        :key="i"
        :faq="faq"
        :isDark="isDark"
      />
    </div>
  </section>
</template>

<script setup>
import FAQItem from './FAQItem.vue'
import { faqs } from '../data/faqs.js'

defineProps({ isDark: Boolean })
</script>
