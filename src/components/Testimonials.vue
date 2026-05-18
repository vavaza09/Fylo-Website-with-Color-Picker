<template>
  <section class="px-6 md:px-24 py-20">
    <div class="max-w-5xl mx-auto grid grid-cols-1 md:grid-cols-3 gap-8 relative">
      <img src="/images/bg-quotes.png" alt="" class="absolute -top-6 left-0 w-8 md:w-12 opacity-80" />

      <div v-for="t in testimonials" :key="t.name"
        class="testimonial-card"
        :class="isDark ? 'bg-[#252d3d]' : 'bg-white'">
        <p class="text-sm leading-relaxed mb-6 opacity-80">{{ t.quote }}</p>
        <div class="flex items-center gap-3">
          <img :src="t.avatar" :alt="t.name" class="w-10 h-10 rounded-full object-cover" />
          <div>
            <p class="font-bold text-sm">{{ t.name }}</p>
            <p class="text-xs opacity-60">{{ t.title }}</p>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup>
defineProps({ isDark: Boolean })

const testimonials = [
  {
    quote: "Fylo has improved our team productivity by an order of magnitude. Since making the switch our team has become a well-oiled collaboration machine.",
    name: "Satish Patel",
    title: "Founder & CEO, Huddle",
    avatar: "/images/profile-1.jpg",
  },
  {
    quote: "Fylo has improved our team productivity by an order of magnitude. Since making the switch our team has become a well-oiled collaboration machine.",
    name: "Bruce McKinnon",
    title: "Founder & CEO, Huddle",
    avatar: "/images/profile-2.jpg",
  },
  {
    quote: "Fylo has improved our team productivity by an order of magnitude. Since making the switch our team has become a well-oiled collaboration machine.",
    name: "Iva Boyd",
    title: "Founder & CEO, Huddle",
    avatar: "/images/profile-3.jpg",
  },
]
</script>
