<template>

  <UHeader 
    class="bg-inverted border-0 text-secondary-700"
    :toggle="{
      color: 'secondary',
      variant: 'subtle',
      class: 'rounded-full'
    }"
    >
    <template #title>
        <div class="justify-center items-center flex gap-2">
            <UBadge class="bg-secondary-700 h-15">
                <UIcon name="i-lucide-rocket" class="bg-inverted size-8" />
            </UBadge>
            <p class="text-xl text-secondary-700">CreativeAgency</p>
        </div> 
    </template>

    <UNavigationMenu :items="items" />

    <template #right>
        <UButton class="font-black bg-secondary-700 text-highlighted" size="md">Start Your Project</UButton>
        <UAvatar name="Dylan Kehbila" src="https://avatars.githubusercontent.com/u/105441863?v=4" />
    </template>

     <template #body>
      <UNavigationMenu :items="items" orientation="vertical" class="-mx-2.5" />
    </template>

  </UHeader>
</template>

<script setup lang="ts">
import type { NavigationMenuItem } from '@nuxt/ui';

const route = useRoute();

const items = computed<NavigationMenuItem[]>(() => [
  { label: 'Home', to: '/', active: route.path === '/' 

  },
  { label: 'About Us', to: '/about', active: route.path === '/about' 

  },
  { label: 'FAQ', to: '/faq', active: route.path === '/faq' 

  },
  { label: 'Contact Us', to: '/contact', active: route.path === '/contact' 

  },
  { label: 'Testimonials', to: '/testimonials', active: route.path === '/testimonials' 

  }
]);
</script>



