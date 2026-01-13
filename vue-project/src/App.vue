<script setup lang="ts">
import Greetings from './components/Greetings.vue'
import Columns from './components/Columns.vue'
</script>

<template>
  <header>

    <div class="container header-container">
      <Greetings msg="Тестовое задание VueJS" />
    </div>
  </header>

  <main>
    <Columns />
  </main>
</template>
