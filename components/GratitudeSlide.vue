<script setup lang="ts">
withDefaults(defineProps<{
  title: string
  label?: string
  variant?: 'intro' | 'highlight'
  people?: string[]
}>(), {
  label: '',
  variant: 'intro',
  people: () => [],
})

const accentColors = ['bg-blue-600', 'bg-yellow-500']
</script>

<template>
  <div class="absolute inset-0 flex items-center justify-center px-10">
    <div class="relative max-w-3xl w-full bg-white/85 text-slate-800 rounded-[28px] shadow-2xl shadow-slate-900/20 ring-1 ring-white/60 backdrop-blur-xl overflow-hidden">
      <div class="h-1.5 bg-gradient-to-r from-blue-700 to-yellow-400" />
      <div class="px-10 py-9">
        <div v-if="label" class="text-xs font-semibold uppercase tracking-wider text-blue-600 mb-2">
          {{ label }}
        </div>
        <h1 class="text-3xl font-bold tracking-tight text-slate-900 leading-tight mb-0">
          {{ title }}
        </h1>
        <div v-if="variant === 'intro'" class="w-10 h-1 rounded-full bg-yellow-400 mt-4 mb-6" />

        <div
          class="text-lg leading-relaxed text-slate-700 [&_p]:mb-3 [&_p:last-child]:mb-0 [&_strong]:text-blue-700 [&_strong]:font-semibold"
          :class="variant === 'highlight' ? 'mt-5' : ''"
        >
          <slot />
        </div>

        <div v-if="people.length" class="mt-6 rounded-2xl bg-gradient-to-br from-blue-50 to-yellow-50/70 ring-1 ring-blue-100 px-6 py-5">
          <div class="text-xs font-semibold uppercase tracking-wider text-blue-600 mb-3.5">
            Особиста подяка
          </div>
          <div class="flex flex-wrap gap-x-10 gap-y-3">
            <div v-for="(person, i) in people" :key="person" class="flex items-center gap-3">
              <span class="h-6 w-1.5 shrink-0 rounded-full" :class="accentColors[i % accentColors.length]" />
              <span class="font-semibold text-slate-900 leading-snug">{{ person }}</span>
            </div>
          </div>
        </div>

        <div v-if="$slots.closing" class="mt-6 italic text-base text-slate-500 leading-relaxed border-l-2 border-yellow-400 pl-4 [&_p]:mb-0">
          <slot name="closing" />
        </div>
      </div>
    </div>
  </div>
</template>
