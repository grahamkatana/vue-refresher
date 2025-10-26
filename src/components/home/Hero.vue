<script setup>
import { defineProps } from 'vue';

defineProps({
  title: {
    type: String,
    default: 'Find your best buy'
  },
  subTitle: {
    type: String,
    default: 'Get a better negotiating price for your next vehicle when you need it through the power of AI'
  },
  buttonText: {
    type: String,
    default: 'Explore Pricing'
  },
  imageUrl: {
    type: String,
    default: 'https://images.unsplash.com/photo-1568605117036-5fe5e7bab0b7?w=1920&q=80' // Sports car image
  }
})
</script>

<template>
  <section class="relative h-[60vh] w-full overflow-hidden">
    <!-- Background Image with Overlay -->
    <div class="absolute inset-0">
      <img 
        :src="imageUrl" 
        alt="Hero background"
        class="w-full h-full object-cover"
      />
      <!-- Dark overlay for better text readability -->
      <div class="absolute inset-0 bg-black/40"></div>
    </div>

    <!-- Content -->
    <div class="relative z-10 flex flex-col items-center justify-center h-full px-4 text-center">
      <!-- Title -->
      <h1 class="text-4xl md:text-5xl lg:text-6xl font-bold text-white mb-4 max-w-4xl leading-tight drop-shadow-2xl">
        {{ title }}
      </h1>

      <!-- Subtitle -->
      <p class="text-base md:text-lg lg:text-xl text-white/90 mb-8 max-w-2xl font-light drop-shadow-lg">
        {{ subTitle }}
      </p>

      <!-- CTA Button -->
      <button class="px-8 py-4 bg-red-500 hover:bg-red-600 text-white text-lg font-semibold rounded-lg shadow-2xl transition duration-300 ease-in-out transform hover:scale-105 active:scale-95">
        {{ buttonText }}
      </button>
    </div>
  </section>
</template>