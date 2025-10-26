<script setup>
import { ref } from 'vue';

const cars = ref([
  {
    id: 1,
    name: 'Tesla Model 3',
    price: '$42,990',
    year: 2024,
    image: 'https://images.unsplash.com/photo-1560958089-b8a1929cea89?w=800&q=80',
    aiPrice: '$40,500',
    savings: '$2,490'
  },
  {
    id: 2,
    name: 'BMW M4',
    price: '$74,900',
    year: 2024,
    image: 'https://images.unsplash.com/photo-1555215695-3004980ad54e?w=800&q=80',
    aiPrice: '$71,200',
    savings: '$3,700'
  },
  {
    id: 3,
    name: 'Mercedes-Benz C-Class',
    price: '$45,600',
    year: 2024,
    image: 'https://images.unsplash.com/photo-1618843479313-40f8afb4b4d8?w=800&q=80',
    aiPrice: '$43,800',
    savings: '$1,800'
  },
  {
    id: 4,
    name: 'Audi A4',
    price: '$40,900',
    year: 2024,
    image: 'https://images.unsplash.com/photo-1606664515524-ed2f786a0bd6?w=800&q=80',
    aiPrice: '$39,100',
    savings: '$1,800'
  },
  {
    id: 5,
    name: 'Porsche 911',
    price: '$106,100',
    year: 2024,
    image: 'https://images.unsplash.com/photo-1503376780353-7e6692767b70?w=800&q=80',
    aiPrice: '$102,500',
    savings: '$3,600'
  },
  {
    id: 6,
    name: 'Ford Mustang',
    price: '$28,900',
    year: 2024,
    image: 'https://images.unsplash.com/photo-1584345604476-8ec5f5e0b6b7?w=800&q=80',
    aiPrice: '$27,200',
    savings: '$1,700'
  },
  {
    id: 7,
    name: 'Chevrolet Corvette',
    price: '$68,300',
    year: 2024,
    image: 'https://images.unsplash.com/photo-1552519507-da3b142c6e3d?w=800&q=80',
    aiPrice: '$65,800',
    savings: '$2,500'
  },
  {
    id: 8,
    name: 'Lexus ES',
    price: '$41,900',
    year: 2024,
    image: 'https://images.unsplash.com/photo-1549317661-bd32c8ce0db2?w=800&q=80',
    aiPrice: '$40,100',
    savings: '$1,800'
  }
]);
</script>

<template>
  <section class="py-8 px-4 bg-black">
    <div class="max-w-7xl mx-auto">
      <!-- Section Header - Left Aligned -->
      <div class="mb-8">
        <h2 class="text-3xl md:text-4xl font-bold text-white mb-2">
          Recommended For You
        </h2>
        <p class="text-gray-400 text-base">
          AI-powered pricing insights to help you get the best deal on your next vehicle
        </p>
      </div>

      <!-- Cars Grid -->
      <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-4">
        <div 
          v-for="car in cars" 
          :key="car.id"
          class="group bg-gray-900 rounded-xl overflow-hidden hover:bg-gray-800 transition-all duration-300 hover:scale-105 hover:shadow-2xl hover:shadow-red-500/20 cursor-pointer border border-gray-800"
        >
          <!-- Car Image -->
          <div class="relative h-40 overflow-hidden">
            <img 
              :src="car.image" 
              :alt="car.name"
              class="w-full h-full object-cover group-hover:scale-110 transition-transform duration-500"
            />
            <!-- Savings Badge -->
            <div class="absolute top-2 right-2 bg-red-500 text-white px-2.5 py-1 rounded-full text-xs font-semibold shadow-lg">
              Save {{ car.savings }}
            </div>
          </div>

          <!-- Car Info -->
          <div class="p-4">
            <!-- Name & Year -->
            <h3 class="text-lg font-bold text-white mb-1 group-hover:text-red-400 transition-colors">
              {{ car.name }}
            </h3>
            <p class="text-gray-400 text-xs mb-3">{{ car.year }} Model</p>

            <!-- Pricing -->
            <div class="space-y-1.5">
              <!-- Original Price -->
              <div class="flex items-center justify-between">
                <span class="text-gray-400 text-xs">Market Price</span>
                <span class="text-gray-400 line-through text-xs">{{ car.price }}</span>
              </div>

              <!-- AI Price -->
              <div class="flex items-center justify-between">
                <span class="text-gray-300 text-sm font-semibold">AI Price</span>
                <span class="text-red-400 font-bold text-lg">{{ car.aiPrice }}</span>
              </div>
            </div>

            <!-- View Details Button -->
            <button class="w-full mt-3 py-2 bg-red-500/10 hover:bg-red-500 text-red-400 hover:text-white text-sm font-semibold rounded-lg transition-all duration-300 border border-red-500/30 hover:border-red-500">
              View Details
            </button>
          </div>
        </div>
      </div>

      <!-- View More Button -->
      <div class="text-center mt-8">
        <button class="px-8 py-3 bg-red-500 hover:bg-red-600 text-white font-semibold rounded-lg shadow-lg transition duration-300 ease-in-out transform hover:scale-105 active:scale-95">
          View All Vehicles
        </button>
      </div>
    </div>
  </section>
</template>