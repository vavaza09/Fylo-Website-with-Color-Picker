<template>
  <div class="faq-item" :class="isDark ? 'border-gray-600' : 'border-gray-300'">
    <button
      class="flex items-center justify-between w-full text-left font-bold text-sm md:text-base"
      :aria-expanded="open"
      @click="open = !open"
    >
      <span>{{ faq.question }}</span>
      <img src="/images/icon-arrow.svg" alt="" class="w-4 transition-transform duration-300"
        :class="open ? 'rotate-180' : ''" />
    </button>

    <Transition name="accordion">
      <p v-if="open" class="mt-4 text-sm leading-relaxed opacity-75 pr-8">
        {{ faq.answer }}
      </p>
    </Transition>
  </div>
</template>

<script setup>
import { ref } from 'vue'
defineProps({ faq: Object, isDark: Boolean })
const open = ref(false)
</script>

<style scoped>
.accordion-enter-active,
.accordion-leave-active {
  transition: all 0.3s ease;
  overflow: hidden;
}
.accordion-enter-from,
.accordion-leave-to {
  max-height: 0;
  opacity: 0;
}
.accordion-enter-to,
.accordion-leave-from {
  max-height: 200px;
  opacity: 1;
}
</style>
