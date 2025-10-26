<script setup>
import { ref } from 'vue';

const isMenuOpen = ref(false);
const searchQuery = ref('');

const toggleMenu = () => {
  isMenuOpen.value = !isMenuOpen.value;
};

const navLinks = [
  { name: 'Home', path: '/' },
  { name: 'Analyze', path: '/analyze' },
  { name: 'Vehicles', path: '/vehicles' },
];

const handleSearch = () => {
  console.log('Searching for:', searchQuery.value);
  // Add your search logic here
};
</script>

<template>
  <nav class="bg-black border-b border-gray-800">
    <div class="max-w-7xl mx-auto px-4">
      <div class="flex items-center justify-between h-16">
        <!-- Logo/Brand -->
        <div class="flex items-center space-x-8">
          <h1 class="text-2xl font-bold text-white tracking-tight">CARAI</h1>
          
          <!-- Desktop Navigation Links -->
          <div class="hidden md:flex items-center space-x-6">
            <a 
              v-for="link in navLinks" 
              :key="link.name"
              :href="link.path"
              class="text-gray-400 hover:text-white text-sm font-medium uppercase tracking-wide transition-colors duration-200"
            >
              {{ link.name }}
            </a>
          </div>
        </div>

        <!-- Search Bar & Auth Buttons (Desktop) -->
        <div class="hidden md:flex items-center space-x-3">
          <!-- Search Bar -->
          <form @submit.prevent="handleSearch" class="flex items-center">
            <input 
              v-model="searchQuery"
              type="text" 
              placeholder="Search vehicles..."
              class="w-64 px-4 py-2 bg-gray-900 text-white text-sm placeholder-gray-500 border border-gray-800 focus:outline-none focus:border-gray-700 transition-colors"
            />
            <button 
              type="submit"
              class="px-5 py-2 bg-red-500 hover:bg-red-600 text-white text-sm font-medium transition-colors duration-200"
            >
              Search
            </button>
          </form>

          <!-- Auth Buttons -->
          <button class="px-5 py-2 text-gray-300 hover:text-white text-sm font-medium border border-gray-700 hover:border-gray-600 transition-colors duration-200">
            Login
          </button>
          <button class="px-5 py-2 bg-red-500 hover:bg-red-600 text-white text-sm font-medium transition-colors duration-200">
            Register
          </button>
        </div>

        <!-- Mobile Menu Button -->
        <button 
          @click="toggleMenu"
          class="md:hidden text-white focus:outline-none"
        >
          <svg class="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24">
            <path 
              v-if="!isMenuOpen"
              stroke-linecap="round" 
              stroke-linejoin="round" 
              stroke-width="2" 
              d="M4 6h16M4 12h16M4 18h16"
            />
            <path 
              v-else
              stroke-linecap="round" 
              stroke-linejoin="round" 
              stroke-width="2" 
              d="M6 18L18 6M6 6l12 12"
            />
          </svg>
        </button>
      </div>

      <!-- Mobile Menu -->
      <div 
        v-if="isMenuOpen"
        class="md:hidden pb-4 border-t border-gray-800 mt-2"
      >
        <div class="flex flex-col space-y-3 pt-4">
          <!-- Mobile Nav Links -->
          <a 
            v-for="link in navLinks" 
            :key="link.name"
            :href="link.path"
            class="text-gray-400 hover:text-white hover:bg-gray-900 px-4 py-2 text-sm font-medium uppercase transition-all duration-200"
          >
            {{ link.name }}
          </a>
          
          <!-- Mobile Search -->
          <form @submit.prevent="handleSearch" class="px-4 pt-2">
            <input 
              v-model="searchQuery"
              type="text" 
              placeholder="Search vehicles..."
              class="w-full px-4 py-2 bg-gray-900 text-white text-sm placeholder-gray-500 border border-gray-800 focus:outline-none focus:border-gray-700 mb-2"
            />
            <button 
              type="submit"
              class="w-full px-5 py-2 bg-red-500 hover:bg-red-600 text-white text-sm font-medium transition-colors duration-200"
            >
              Search
            </button>
          </form>

          <!-- Mobile Auth Buttons -->
          <div class="flex flex-col space-y-2 px-4 pt-2">
            <button class="px-5 py-2 text-gray-300 hover:text-white text-sm font-medium border border-gray-700 hover:border-gray-600 transition-colors duration-200">
              Login
            </button>
            <button class="px-5 py-2 bg-red-500 hover:bg-red-600 text-white text-sm font-medium transition-colors duration-200">
              Register
            </button>
          </div>
        </div>
      </div>
    </div>
  </nav>
</template>