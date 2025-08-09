<script setup>
import AppButton from './components/AppButton.vue';
</script>

<template>
  <main class="main">
    <AppButton>Search</AppButton>
  </main>
</template>

<style scoped>
.main {
  background: var(--color-bg-card);
  padding: 60px 50px;
  border-radius: 25px;
}
</style>
