<script setup>
import { ref } from 'vue'

import Stat from './components/Stat.vue';
import CitySelect from './components/CitySelect.vue';

const currentDate = ref(new Date().toLocaleDateString())

const label = 'Влажность';
const stat = '90%';

const data = {
  label: 'Осадки',
  stat: '100 мм',
};
</script>

<template>
  <main class="main">
    <h1>Date: {{ currentDate }}</h1>
    <Stat :label="label" :stat="stat" />
    <Stat v-bind="data" />

    <CitySelect />

  </main>
</template>

<style scoped>
.main {
  background-color: var(--color-bg);
  color: var(--color-primary);
  padding: 60px 50px;
  border-radius: 25px;
}
</style>
