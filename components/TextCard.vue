<script setup lang="ts">
withDefaults(
  defineProps<{
    title?: string
    accent?: string
  }>(),
  {
    accent: 'bg-sky-500',
  },
)
</script>

<template>
  <div class="relative max-w-xl">
    <div class="absolute left-0 top-4 bottom-4 w-1 rounded-full" :class="accent" />
    <div class="ml-4 bg-slate-900/55 text-slate-50 px-6 py-4 rounded-2xl shadow-md border border-slate-700/30 backdrop-blur-md">
      <h3 v-if="title" class="font-semibold mb-2">{{ title }}</h3>
      <slot />
    </div>
  </div>
</template>
