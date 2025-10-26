<script setup>
import axios from 'axios';
import { ref, onMounted } from 'vue'

const count = ref(0);
const name = ref('');
const todos = ref([
  'Clean the house',
  'Wash the car',
  'Do the dishes',
  'Work on the project',
  'Go to the gym',
  'Read a book',
])

const addTodo = () => {
  if(name.value.trim().length > 0){
    todos.value.push(name.value);
    name.value = '';
  }
}

const removeTodo = (index) => {
  todos.value.splice(index, 1);
}

onMounted(async () => {
  console.log('Mounted');
  const response = await axios.get('https://jsonplaceholder.typicode.com/todos');
  todos.value = response.data.slice(0, 100).map(todo => todo.title);
  console.log(response.data);
})
</script>

<template>
  <div class="min-h-screen bg-gradient-to-br from-blue-50 to-indigo-100 py-8 px-4">
    <div class="max-w-2xl mx-auto">
      <div class="bg-white rounded-lg shadow-xl overflow-hidden">
        <!-- Header -->
        <div class="bg-gradient-to-r from-blue-500 to-indigo-600 px-6 py-4">
          <h5 class="text-2xl font-bold text-white">📝 Todo List</h5>
          <p class="text-blue-100 text-sm mt-1">{{ todos.length }} tasks total</p>
        </div>

        <!-- Add Todo Form -->
        <form @submit.prevent="addTodo" class="p-6 border-b border-gray-200">
          <div class="flex gap-3">
            <input 
              type="text" 
              v-model="name" 
              placeholder="Add a new todo..."
              class="flex-1 px-4 py-3 border border-gray-300 rounded-lg focus:ring-2 focus:ring-blue-500 focus:border-transparent outline-none transition"
            >
            <button 
              type="submit" 
              class="px-6 py-3 bg-blue-500 hover:bg-blue-600 text-white font-semibold rounded-lg shadow-md transition duration-200 ease-in-out transform hover:scale-105 active:scale-95"
            >
              Add Todo
            </button>
          </div>
        </form>

        <!-- Todo List -->
        <ul class="divide-y divide-gray-200">
          <li 
            v-for="(todo, index) in todos" 
            :key="index"
            class="flex items-center justify-between px-6 py-4 hover:bg-gray-50 transition group"
          >
            <span class="text-gray-700 flex-1">{{ todo }}</span>
            <button 
              @click="removeTodo(index)"
              class="ml-4 px-3 py-1 bg-red-500 hover:bg-red-600 text-white font-medium rounded-md shadow-sm transition duration-200 ease-in-out transform hover:scale-110 active:scale-95 opacity-0 group-hover:opacity-100"
            >
              ✕
            </button>
          </li>
        </ul>

        <!-- Empty State -->
        <div v-if="todos.length === 0" class="px-6 py-12 text-center">
          <p class="text-gray-400 text-lg">No todos yet. Add one above! 🎉</p>
        </div>
      </div>
    </div>
  </div>
</template>