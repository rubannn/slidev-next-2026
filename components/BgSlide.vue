<script setup lang="ts">
withDefaults(
  defineProps<{
    src?: string
    overlay?: string
  }>(),
  {
    src: '/images/back.png',
    overlay: 'bg-black/15',
  },
)
</script>

<template>
  <div class="absolute inset-0 -z-10 overflow-hidden">
    <img :src="src" class="w-full h-full object-cover" />
    <div class="absolute inset-0" :class="overlay" />
  </div>
  <slot />
</template>
