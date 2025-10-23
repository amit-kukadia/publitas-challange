<script setup>
import ImageSlider from './components/ImageSlider.vue'
</script>

<template>
  <div class="container">
    <h1>Publitas Frontend Code Challenge</h1>
    <ImageSlider />
  </div>
</template>

<style>
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

body {
  font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Oxygen, Ubuntu, Cantarell, sans-serif;
  background: #f5f5f5;
  padding: 40px 20px;
}

.container {
  max-width: 1200px;
  margin: 0 auto;
}

h1 {
  color: #42b883;
  text-align: center;
  margin-bottom: 40px;
  font-size: 2.5rem;
  font-weight: 300;
}
</style>
