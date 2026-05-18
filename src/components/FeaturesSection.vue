<template>
  <section class="px-6 md:px-24 py-20">
    <div class="grid grid-cols-1 md:grid-cols-2 gap-16 max-w-4xl mx-auto">
      <div v-for="feature in features" :key="feature.title" class="flex flex-col items-center text-center gap-4">
        <img :src="feature.icon" :alt="feature.title" class="w-16 h-16" />
        <h3 class="font-bold text-lg">{{ feature.title }}</h3>
        <p class="text-sm opacity-75 leading-relaxed">{{ feature.desc }}</p>
      </div>
    </div>
  </section>
</template>

<script setup>
const features = [
  {
    icon: '/images/icon-access-anywhere.svg',
    title: 'Access your files from anywhere',
    desc: 'The ability to use a smartphone, tablet, or computer to access your account means your files follow you everywhere.',
  },
  {
    icon: '/images/icon-security.svg',
    title: 'Security you can trust',
    desc: '2-factor authentication and user-controlled encryption are just a couple of the security features we allow to help secure your files.',
  },
  {
    icon: '/images/icon-collaboration.svg',
    title: 'Real-time collaboration',
    desc: 'Securely share files and folders with friends, family and colleagues for live collaboration. No email attachments required.',
  },
  {
    icon: '/images/icon-any-file.svg',
    title: 'Any file, anywhere',
    desc: 'Whether you\'re sharing holidays photos or work documents, Fylo has send it all, quickly and safely.',
  },
]
</script>
