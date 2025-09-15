<!-- <script setup lang="ts">
import { ref } from 'vue'

defineProps<{ msg: string }>()

const count = ref(0)
</script>

<template>
  <h1>{{ msg }}</h1>

  <div class="card">
    <button type="button" @click="count++">count is {{ count }}</button>
    <p>
      Edit
      <code>components/HelloWorld.vue</code> to test HMR
    </p>
  </div>

  <p>
    Check out
    <a href="https://vuejs.org/guide/quick-start.html#local" target="_blank"
      >create-vue</a
    >, the official Vue + Vite starter
  </p>
  <p>
    Learn more about IDE Support for Vue in the
    <a
      href="https://vuejs.org/guide/scaling-up/tooling.html#ide-support"
      target="_blank"
      >Vue Docs Scaling up Guide</a
    >.
  </p>
  <p class="read-the-docs">Click on the Vite and Vue logos to learn more</p>
</template>

<style scoped>
.read-the-docs {
  color: #888;
}
</style> -->
<script lang="ts" setup>
import { onMounted, ref } from 'vue';

const list = ref<ZhiHuHot[]>([]);
const api = 'https://m1.apifoxmock.com/m1/7074910-0-default'
const getData = async () => {
  const url = `${api}/zhihuHot/list`
  let response = await fetch(url);
  const res: ZhiHuHotList = await response.json();
  list.value = res.data;
};

onMounted(() => {
  getData();
});

const toggleHot = (id: number) => {
  window.open(`https://www.zhihu.com/question/${id}`);
};
</script>

<template>
  <div class="bg-#a992d5 dark:bg-pink">
  <div v-for="item in list" :key="item.id">
    <div class="hot">
        {{ item.target.title }}
        <img :src="item.children[0].thumbnail">
    </div>
  </div>
  </div>
</template>
<style scoped>
.hot{
    background-color: green;
    margin: 4px 0;
    padding: 12px;
    border-radius: 12px;
    display: flex;
    align-items: center;
    gap:8px;
}
img{
    width: 200px;
    aspect-ratio: 4/3;
    margin-left: auto;
}

</style>