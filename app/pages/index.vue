<template>
    <div class="">

      <UPageHero
        class="bg-secondary-50 "
        description="A Nuxt/Vue-integrated UI library providing a rich set of fully-styled, accessible and highly customizable components for building modern web applications."
        orientation="horizontal"
        :links="links"
        :ui="{
            description:'text-lg text-secondary-500',
        }"
  >
    <template #title>
      <span class="text-7xl font-black text-black">
        Innovating the
        <span class="text-blue-600">
          Digital
        </span>
        Frontier.
      </span>
    </template>  

    <template #headline>
      <span
        class="inline-flex items-center gap-2  bg-secondary-200 text-secondary-700 px-4 py-1 rounded-full text-sm font-bold"
      >
        <Icon name="heroicons:sparkles-20-solid" class="w-4 h-4" />
        AWARD WINNING AGENCY
      </span>
    </template>
    <img
      src="https://lh3.googleusercontent.com/aida-public/AB6AXuCUfYalI7fljUMh6rt7sGRjM5knp7a5J3GM6wvjuHUjaCh2gYyvgU-6VOjKCYcRxigZjq_qckg-J5UzQRxhJKT4aFq2xTn3y9kOUCn5vKcKYJEfBWHYuI3J-RkONM1onzX6QB5Sckn5ua75YjD7srco5W0nR5S5mFbg44cNgIqPU1w-_bKuWJ8DSnoUHFeR3pCou-ybyoRz3DUkIMpqhtFDNLtaHmTA6B7XqhfD2EWh53C1W5UpF0MR_jzdG9OK_D9fWp9_FUWxoj6c"
      alt="App screenshot"
      class="rounded-lg shadow-2xl ring ring-default rotate-3 hover:rotate-0 transition-all duration-500"
    />
  </UPageHero>

<!-- STILL TO EDIT THIS TEXT GRID  -->
  <<UPageGrid :columns="2" gap="12" class="px-10 mt-10">
    
    <UPageFeature
      title="OUR EXPERTISE"
      description="Comprehensive digital solutions tailored to your business needs."
      :ui="{
        description:'text-4xl text-inverted font-bold',
        title:'text-md text-secondary-500 uppercase font-semibold'
      }"
    />

    <UPageFeature
      title=" "
      description="We combine strategy, design and technology to help brands thrive in the  modern era."
      :ui="{
        description:'text-xl text-secondary-700 font-light mt-15'
      }"
    />
  </UPageGrid>>
  
  <UPageGrid 
    class="mt-10 px-10 mb-9"  
    :columns="{ base: 1, md: 2, lg: 3 }"
    gap="12"
    >
    <UPageCard 
      v-for="(card, index) in cards"
      :key="index"
      v-bind="card"
      class="py-15 text-lg"
      :ui="{
        title: 'text-2xl font-bold text-secondary-700 mb-2',
        description: 'text-xl text-secondary-500 '
      }"
    />
  </UPageGrid>

   <UPageSection
    title="Beautiful Vue UI components"
    description="Nuxt UI provides a comprehensive suite of components and utilities to help you build beautiful and accessible web applications with Vue and Nuxt."
    :links="links"
    class="bg-secondary-700"
  />

  </div>
</template>

<script setup lang="ts">
import type { ButtonProps } from '@nuxt/ui'

const section = ref([
  {
    title: 'OUR EXPERTISE',
    description: 'Comprehensive digital solutions tailored to your business needs.'
  },
  {
    title: ' ',
    description: 'We combine strategy, design and technology to help brands thrive in the  modern era.'
  }
])

const links = ref<ButtonProps[]>([
  {
    label: 'Sart Your Project',
    to: '/docs/getting-started',
    trailingIcon: 'i-lucide-arrow-right',
    color: 'secondary',
    variant: 'solid',
    size: 'xl'
  },
  {
    label: 'View Projects',
    to: '/docs/getting-started/theme/design-system',
    color: 'success',
    variant: 'subtle',
    size: 'xl'
  }
])

const cards = ref([
  {
    title: 'UI/UX Design',
    description: 'Creating intuitive and beautiful interfaces that users love. We focus on accessibility and emotional connection. ',
    icon: 'i-lucide-notebook-pen',
    to: 'figma.com/design'
  },
  {
    title: 'Web Development',
    description: 'Building robust, scalable and high-peformance web applications using the latest cutting-edge technologies.',
    icon: 'i-lucide-code',
    to: 'nuxt.com/docs/getting-started'
  },
  {
    title: 'Brand Strategy',
    description: 'Defining your unique identity and positioning in the digital market to stand out from the competition.',
    icon: 'i-lucide-layers-2',
    to: 'twitter.com/nuxt_js'
  }
])

const persons =ref([
  {
    title: '99',
    description: '"The level of creativity and technical expertise this team brought to our project was truly transformative. Highly recommended forany scaling startup!"'
  },
  {
    title: '99',
    description: '"Professonal, responsive, and incrediby talented. They did not just build website; they built our digital future and helped us scale globally."'
  },
  {
    title: '99',
    description: '"From concept to launch, their team was a pleasure to work with. They delivered a stunning website that perfectly captured our brand and vision."'
  }
])
</script>







