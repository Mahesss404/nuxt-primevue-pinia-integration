<template>
  <div class="min-h-screen flex flex-col">
    <NuxtRouteAnnouncer />
    <Header />
    
    <main class="flex-grow container mx-auto p-4 max-w-2xl">
      <div class="bg-white rounded-lg shadow-md p-6">
        <!-- Add New Todo -->
        <div class="flex gap-2 mb-6">
          <InputText 
            v-model="store.newTodo" 
            placeholder="Add a new task..." 
            class="flex-grow text-red-500 "
            @keyup.enter="addTodo"
            
          />
          <Button 
            icon="pi pi-plus" 
            label="Add" 
            @click="addTodo"
            :disabled="!store.newTodo.trim()"
          />
        </div>

        <!-- Todo List -->
        <div v-if="store.todos.length > 0" class="space-y-3">
          <div 
            v-for="todo in store.todos" 
            :key="todo.id"
            class="flex items-center p-3 border rounded-lg text-red-500 hover:bg-gray-50 transition-colors"
            :class="{ 'bg-gray-50': todo.completed }"
          >
            <Checkbox 
              :model-value="todo.completed"
              binary 
              class="mr-3"
              @update:model-value="store.toggleTodo(todo.id)"
            />
            <span 
              class="flex-grow"
              :class="{ 'line-through text-gray-500': todo.completed }"
            >
              {{ todo.text }}
            </span>
            <Button 
              icon="pi pi-trash"
              rounded 
              severity="danger"
              @click="store.removeTodo(todo.id)"
              aria-label="Remove"
              class="bg-red-500"
            />
          </div>
        </div>
        
        <!-- Empty State -->
        <div v-else class="text-center py-8 text-gray-500">
          <i class="pi pi-inbox text-4xl mb-2"></i>
          <p>No tasks yet. Add one above!</p>
        </div>
      </div>
    </main>
    
    <Footer />
  </div>
</template>

<script setup>
import { useTodoStore } from './stores/todo.js';
import Footer from './components/footer.vue';
import Header from './components/header.vue';

const store = useTodoStore();

const addTodo = () => {
  store.addTodo();
};
</script>
