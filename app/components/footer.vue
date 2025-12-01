<template>
  <footer class="bg-gray-100 p-4 mt-8">
    <div class="container mx-auto text-center text-gray-600 text-sm">
      <p>© {{ currentYear }} Todo Website for talenavi. All rights reserved.</p>
      <p class="mt-2">Built using Nuxt 3, Pinia, and PrimeVue</p>
    </div>
  </footer>
</template>

<script setup>
const currentYear = new Date().getFullYear();
</script>