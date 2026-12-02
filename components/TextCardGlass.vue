<script setup lang="ts">
withDefaults(
  defineProps<{
    title?: string
    accent?: string
  }>(),
  {
    accent: 'bg-blue-600',
  },
)
</script>

<template>
  <div class="h-full flex items-center justify-center">
    <div class="relative max-w-xl group">
      <div
        class="absolute -inset-px rounded-[28px] opacity-30 blur transition-opacity group-hover:opacity-50"
        :class="accent"
      />
      <div class="relative bg-white/75 text-slate-800 px-7 py-6 rounded-[28px] shadow-2xl shadow-blue-900/10 ring-1 ring-blue-200/60 backdrop-blur-xl">
        <div class="flex items-center gap-2 mb-3">
          <span class="h-2 w-2 rounded-full" :class="accent" />
          <span class="h-px flex-1 bg-blue-200" />
        </div>
        <h3 v-if="title" class="font-semibold text-lg tracking-tight mb-2 text-blue-700">
          {{ title }}
        </h3>
        <div class="text-base leading-relaxed [&_p]:mb-3 [&_p:last-child]:mb-0">
          <slot />
        </div>
      </div>
    </div>
  </div>
</template>
