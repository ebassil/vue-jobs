<script setup lang="ts">
import type { PropType } from 'vue'
import { ref, computed } from 'vue'
import { RouterLink } from 'vue-router'
import type { Job } from '@/interfaces/job'

const props = defineProps({
  job: {
    type: Object as PropType<Job>,
    required: true,
  },
})

const toggleFullDescription = () => {
  showFullDescription.value = !showFullDescription.value
}
const showFullDescription = ref(false)
const truncatedDescription = computed(() => {
  if (props.job.description.length > 100 && !showFullDescription.value) {
    return props.job.description.substring(0, 100) + '...'
  }
  return props.job.description
})
</script>

<template>
  <div class="bg-white rounded-xl shadow-md relative">
    <div class="p-4">
      <div class="mb-6">
        <div class="text-gray-600 my-2">{{ job.type }}</div>
        <h3 class="text-xl font-bold">{{ job.title }}</h3>
      </div>

      <div class="mb-5">
        <div>
          {{ truncatedDescription }}
        </div>
        <button
          class="text-green-300 hover:text-green-600 cursor-default hover:cursor-pointer mb-5"
          @click="toggleFullDescription"
        >
          {{ showFullDescription ? 'Show Less' : 'Read More' }}
        </button>
      </div>

      <h3 class="text-green-500 mb-2">{{ job.salary }}</h3>

      <div class="border border-gray-100 mb-5"></div>

      <div class="flex flex-col lg:flex-row justify-between mb-4">
        <div class="text-orange-700 mb-3">
          <i class="pi pi-map-marker text-lg text-orange-700"></i>
          {{ job.location }}
        </div>
        <RouterLink
          :to="'/jobs/' + job.id"
          class="h-9 bg-green-500 hover:bg-green-600 text-white px-4 py-2 rounded-lg text-center text-sm"
        >
          Read More
        </RouterLink>
      </div>
    </div>
  </div>
</template>
