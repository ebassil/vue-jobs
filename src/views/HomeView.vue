<script setup lang="ts">
import Hero from '@/componenets/Hero.vue'
import HomeCards from '@/componenets/HomeCards.vue'
import JobListings from '@/componenets/JobListings.vue'
</script>

<template>
  <Hero title="Title" subtitle="subtitle" />
  <HomeCards />
  <JobListings :limit="3" :showButton="true" />
</template>
