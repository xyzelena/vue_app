<script setup>
import { ref } from 'vue'

const currentDate = ref(new Date().toLocaleDateString())
</script>

<template>
  <h1>{{ currentDate }}</h1>
</template>

<style scoped></style>
