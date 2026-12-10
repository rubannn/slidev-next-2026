<script setup lang="ts">
withDefaults(
  defineProps<{
    title?: string
    accent?: string
  }>(),
  {
    accent: 'bg-gradient-to-r from-blue-700 to-yellow-400',
  },
)
</script>

<template>
  <div class="h-full flex items-center justify-center">
    <div class="relative max-w-3xl w-full bg-white/85 text-slate-800 rounded-[28px] shadow-2xl shadow-slate-900/20 ring-1 ring-white/60 backdrop-blur-xl overflow-hidden">
      <div class="h-1.5" :class="accent" />
      <div class="px-9 py-8">
        <h3 v-if="title" class="text-3xl font-bold tracking-tight text-slate-900 leading-tight mb-4">
          {{ title }}
        </h3>
        <div class="text-lg leading-relaxed text-slate-700 [&_p]:mb-3 [&_p:last-child]:mb-0 [&_strong]:text-blue-700 [&_strong]:font-semibold">
          <slot />
        </div>
      </div>
    </div>
  </div>
</template>
