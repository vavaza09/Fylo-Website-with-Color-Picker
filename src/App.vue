<template>
  <div :class="isDark ? 'dark bg-[#1d2230] text-white' : 'bg-white text-gray-800'" class="min-h-screen transition-colors duration-300">
    <NavBar :isDark="isDark" @toggle-dark="isDark = !isDark" />
    <HeroSection :isDark="isDark" />
    <FeaturesSection />
    <ProductivitySection :isDark="isDark" />
    <FAQ :isDark="isDark" />
    <Testimonials :isDark="isDark" />
    <CTASection :isDark="isDark" />
    <FooterSection :isDark="isDark" />
  </div>
</template>

<script setup>
import { ref } from 'vue'
import NavBar from './components/NavBar.vue'
import HeroSection from './components/HeroSection.vue'
import FeaturesSection from './components/FeaturesSection.vue'
import ProductivitySection from './components/ProductivitySection.vue'
import FAQ from './components/FAQ.vue'
import Testimonials from './components/Testimonials.vue'
import CTASection from './components/CTASection.vue'
import FooterSection from './components/FooterSection.vue'

const isDark = ref(false)
</script>
