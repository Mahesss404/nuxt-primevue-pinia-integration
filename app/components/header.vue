<template>
  <header class="bg-primary-500 text-white p-4 shadow-md">
    <div class="container mx-auto flex justify-between items-center">
      <div class="flex items-center space-x-2">
        <i class="pi pi-check-circle text-2xl"></i>
        <h1 class="text-2xl font-bold">Todo App</h1>
      </div>
      <div v-if="store.todos.length > 0" class="text-sm">
        {{ store.activeTodos.length }} items left
      </div>
    </div>
  </header>
</template>

<script setup lang="ts">
import { useTodoStore } from "../stores/todo";

const store = useTodoStore();
</script>