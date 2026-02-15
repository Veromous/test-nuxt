<script setup lang="ts">
import { link } from '#build/ui';
import type { FooterColumn } from '@nuxt/ui'
import type { ButtonProps } from '@nuxt/ui';

const links = ref<ButtonProps[]>([
  {
    icon: 'i-lucide-chromium',
    to: './docs/getting-started',
    color: 'neutral',
    variant: 'subtle',
    size: 'md'
  },
  {
    icon: 'i-lucide-github',
    to: './docs/getting-started/theme/design-system',
    color: 'neutral',
    variant: 'subtle',
    size: 'md'
  },
  {
    icon: 'i-lucide-twitter',
    to: './docs/getting-started/theme/design-system',
    color: 'neutral',
    variant: 'subtle',
    size: 'md'
  }
])

const columns: FooterColumn[] = [
  {
    label: 'Community',
    children: [
      {
        label: 'Nuxters',
        to: 'https://nuxters.nuxt.com',
        target: '_blank'
      },
      {
        label: 'Video Courses',
        to: 'https://masteringnuxt.com/nuxt3?ref=nuxt',
        target: '_blank'
      },
      {
        label: 'Nuxt on GitHub',
        to: 'https://github.com/nuxt',
        target: '_blank'
      }
    ]
  },
  {
    label: 'Solutions',
    children: [
      {
        label: 'Nuxt Content',
        to: 'https://content.nuxt.com/',
        target: '_blank'
      },
      {
        label: 'Nuxt DevTools',
        to: 'https://devtools.nuxt.com/',
        target: '_blank'
      },
      {
        label: 'Nuxt Image',
        to: 'https://image.nuxt.com/',
        target: '_blank'
      },
      {
        label: 'Nuxt UI',
        to: 'https://ui.nuxt.com/',
        target: '_blank'
      }
    ]
  }
]
</script>

<template>
  <UFooterColumns :columns="columns" :links="link" class="text-secondary-700 mt-4 px-8">

    <template #right>
      <UFormField name="email" label="Subscribe to our newsletter" size="lg" class="text-secondary-700">
        <UInput type="email" class="w-full">
          <template #trailing>
            <UButton type="submit" size="xs" color="secondary" label="Subscribe" />
          </template>
        </UInput>
      </UFormField>
    </template>
  </UFooterColumns>
</template>
