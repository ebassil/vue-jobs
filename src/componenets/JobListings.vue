<script setup lang="ts">
import { reactive, onMounted } from 'vue'
import type { PropType } from 'vue'
import JobListing from './JobListing.vue'
import { RouterLink } from 'vue-router'
import PulseLoader from 'vue-spinner/src/PulseLoader.vue'
import axios from 'axios'
import type { Job } from '@/interfaces/job'

defineProps({
  limit: Number as PropType<number>,
  showButton: { type: Boolean as PropType<boolean>, default: false },
})
const state = reactive({ jobs: [] as Job[], isLoading: true })

const fetchDataWithDelay = async (delayMs: number) => {
  // introduce delay
  await new Promise((resolve) => {
    setTimeout(resolve, delayMs)
  })

  // call axios to fetch data
  try {
    const response = await axios.get('/api/jobs')

    state.jobs = response.data
  } catch (error) {
    console.error('Error fetching jobs:', error)
  } finally {
    state.isLoading = false
  }
}

onMounted(async () => {
  await fetchDataWithDelay(500)
    .then((data) => {
      // data fetched successfully
    })
    .catch((error) => {
      console.error('Error during data fetch:', error)
    })
})
</script>

<template>
  <section class="bg-blue-50 px-4 py-10">
    <div class="container-xl lg:container m-auto">
      <h2 class="text-3xl fong-bold text-green-500 mb-6 text-center">Browse Jobs</h2>
      <div v-if="state.isLoading" class="text-center text-gray-500 py-6">
        <PulseLoader :loading="state.isLoading" />
      </div>
      <div v-else class="grid grid-cols-1 md:grid-cols-3 gap-6">
        <JobListing
          v-for="job in state.jobs.slice(0, limit || state.jobs.length)"
          :key="job.id"
          :job="job"
        />
      </div>
    </div>
  </section>

  <section v-if="showButton" class="m-auto max-w-lg my-10 px-6">
    <RouterLink
      to="/jobs"
      class="block bg-black text-white text-center py-4 px-6 rounded-xl hover:bg-gray-700"
      >View All Jobs</RouterLink
    >
  </section>
</template>
