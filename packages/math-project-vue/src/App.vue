<script setup lang="ts">
import dayjs from 'dayjs';
import { toggleTheme } from './components/hooks/dark';

</script>

<template>
  <div class="dark:bg-red">
    <button border-none class="outline-transparent" icon-button @click="toggleTheme">
    <div i="dark"></div>
    </button>
  </div>
  <div text="5 primary" bg-warning>{{ dayjs().format("YYYY年MM月DD日 HH:mm:ss") }}</div>
  <div class="size-20 text-red m-auto"></div>
</template>

<style scoped>
.logo {
  height: 6em;
  padding: 1.5em;
  will-change: filter;
  transition: filter 300ms;
}
.logo:hover {
  filter: drop-shadow(0 0 2em #646cffaa);
}
.logo.vue:hover {
  filter: drop-shadow(0 0 2em #42b883aa);
}
</style>

