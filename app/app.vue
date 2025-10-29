<script setup>
import search from '@/assets/search.svg'

import { ref } from 'vue'

const naam = ref('') 
</script>

<template>
  <Header>
    <template #menu>
      <li><NuxtLink to="/">Home</NuxtLink></li>
       <li><NuxtLink to="/blog">blog</NuxtLink></li>

    </template>
  </Header>


  <main>
    <h1>Nuxt/Vue</h1>

      <img src="/images/IMG_2743.jpg" alt="Autumn" width="300" height="480" fetchpriority="high"/>

      <img :src="search" alt="search" />

      <div>
    <input v-model="naam" placeholder="Wat is je naam?" />
    <p>Hallo, {{ naam }}!</p>
  </div>
  </main>
</template>
