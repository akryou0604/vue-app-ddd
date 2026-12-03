<script setup lang="ts">
import post from './components/post.vue'
import {ref,onMounted} from 'vue'

const posts =ref<{title:string,image:strings}[]>([])

onMounted(async () => {
    const res = await fetch('https://jsonplaceholder.typicode.com/photos');
    const data = await res.json();
    posts.value = data;
})
</script>

<template>
  <post title="post 1" image="https://i.ytimg.com/vi/We-oF7iEaUE/maxresdefault.jpg" />
  <post title="post 2" image="https://stickershop.line-scdn.net/stickershop/v1/product/1472301/LINEStorePC/main.png?v=1" />
    <div v-for="post in posts" :key="post.id">
        <post :title="post.title" :image="post.url" />
    </div>
</template>

