<script lang="ts" setup>
/// <reference types="../../node_modules/.vue-global-types/vue_3.5_0.d.ts" />
import type { PropType } from 'vue'

defineProps({
  title: {
    type: String as PropType<string>,
    default: 'Become a Vue Dev',
  },
  subtitle: {
    type: String as PropType<string>,
    default: 'Find the Vue job that fits your skills and needs',
  },
})
</script>

<template>
  <section class="bg-green-700 py-20 mb-4">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 flex flex-col items-center">
      <div class="text-center">
        <h1 class="text-4xl font-extrabold text-white sm:text-5xl md:text-6xl">{{ title }}</h1>
        <p class="my-4 text-xl text-white">{{ subtitle }}</p>
      </div>
    </div>
  </section>
</template>
