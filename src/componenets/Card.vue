<script setup lang="ts">
import type { PropType } from 'vue'

defineProps({
  bg: {
    type: String as PropType<string>,
    default: 'bg-gray-100',
  },
})
</script>

<template>
  <div :class="`${bg} p-6 rounded-lg shadow-md`">
    <slot></slot>
  </div>
</template>
