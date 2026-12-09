<script setup>
import { computed } from 'vue'
import { useLanguageStore } from '@/stores/language.js'

/** Marks a project that is still being built (`inProgress: true` in `projects.js`). */
const languageStore = useLanguageStore()
const label = computed(() => languageStore.t.projects.inProgressBadge)
</script>

<template>
  <span
    class="inline-flex items-center rounded-full bg-amber-500/12 px-2.5 py-0.5 text-xs font-medium text-amber-700 dark:bg-amber-400/15 dark:text-amber-200"
  >
    {{ label }}
  </span>
</template>
