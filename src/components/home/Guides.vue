<script setup>
import { ref } from 'vue';

const guides = [
  {
    title: 'Understanding Your AI Analysis',
    icon: '🤖',
    description: 'Our AI analyzes vehicle inspection reports using advanced algorithms to give you actionable insights.',
    points: [
      'Comprehensive safety assessment of critical components',
      'Detailed cost analysis in South African Rands (R)',
      'Known issues research for specific makes and models',
      'Fair market value calculation and negotiation strategy',
      'Long-term ownership cost predictions'
    ]
  },
  {
    title: 'Safety Ratings Explained',
    icon: '🛡️',
    badge: 'Critical',
    description: 'We prioritize your safety above all else. Here\'s what each rating means:',
    ratings: [
      { level: 'SAFE', color: 'text-green-400', desc: 'All critical safety systems functioning properly, no immediate concerns' },
      { level: 'CAUTION', color: 'text-yellow-400', desc: 'Minor issues detected, safe to drive but repairs recommended soon' },
      { level: 'DANGEROUS', color: 'text-red-400', desc: 'Critical safety hazards present - DO NOT PURCHASE without major repairs' }
    ],
    warning: 'Any vehicle with 0mm tire tread, poor suspension, or missing safety components automatically receives a DANGEROUS rating.'
  },
  {
    title: 'Recommendation Categories',
    icon: '📊',
    description: 'We categorize vehicles into four clear recommendation levels:',
    categories: [
      { emoji: '🟢', level: 'GREEN', label: 'Recommended', color: 'text-green-400', desc: 'Excellent condition, minimal repairs (<R3,000), safe purchase' },
      { emoji: '🟡', level: 'YELLOW', label: 'Caution', color: 'text-yellow-400', desc: 'Good with minor concerns, negotiate based on repair costs' },
      { emoji: '🟠', level: 'ORANGE', label: 'Significant Concerns', color: 'text-orange-400', desc: 'Multiple issues, high costs (R10k-R20k), negotiate heavily' },
      { emoji: '🔴', level: 'RED', label: 'Avoid', color: 'text-red-400', desc: 'Safety hazards, excessive costs (>R20k), do not purchase' }
    ]
  },
  {
    title: 'Cost Breakdown',
    icon: '💰',
    description: 'We calculate your total investment, not just the asking price:',
    costs: [
      { category: 'Immediate Repairs', items: ['Tires: R1,500-R2,000 each', 'Suspension: R8,000-R15,000', 'Brakes: R1,500-R3,000'] },
      { category: 'Condition Adjustments', items: ['Below average body: -R5,000 to -R15,000', 'Poor interior: -R3,000 to -R8,000'] },
      { category: 'Risk Premiums', items: ['German luxury 8-10+ years: -R8,000 to -R15,000', 'Multiple system concerns: -R5,000 to -R12,000'] },
      { category: 'Known Issues Buffer', items: ['Budget for imminent failures (e.g., DPF at 120k km = R15,000-R25,000)'] }
    ]
  },
  {
    title: 'Red Flags to Watch',
    icon: '⚠️',
    description: 'Critical warning signs that should make you think twice:',
    flags: [
      { flag: 'Mixed tire brands', risk: 'Indicates poor maintenance history' },
      { flag: 'Oil leaks', risk: 'May signal major engine/transmission problems' },
      { flag: 'Multiple "Poor" ratings', risk: 'Compounding issues increase total cost' },
      { flag: 'Dashboard warning lights', risk: 'Expensive electrical/computer repairs ahead' },
      { flag: 'German luxury 10+ years', risk: 'Maintenance costs skyrocket exponentially' },
      { flag: 'High annual mileage', risk: 'Commercial use means premature wear' }
    ]
  }
];
</script>

<template>
  <section class="py-12 px-4 bg-black">
    <div class="max-w-7xl mx-auto">
      <!-- Section Header -->
      <div class="mb-12">
        <h2 class="text-3xl md:text-4xl font-bold text-white mb-3">
          How It Works
        </h2>
        <p class="text-gray-400 text-base max-w-3xl">
          Understanding your vehicle inspection report and making informed purchase decisions with AI-powered insights
        </p>
      </div>

      <!-- Guides Grid -->
      <div class="space-y-8">
        <!-- Guide 1: Understanding AI Analysis -->
        <div class="bg-gray-900/50 border border-gray-800 rounded-xl p-8 hover:border-gray-700 transition-colors">
          <div class="flex items-start space-x-4 mb-6">
            <span class="text-4xl">{{ guides[0].icon }}</span>
            <div class="flex-1">
              <h3 class="text-2xl font-bold text-white mb-2">{{ guides[0].title }}</h3>
              <p class="text-gray-400">{{ guides[0].description }}</p>
            </div>
          </div>
          <div class="grid md:grid-cols-2 gap-4">
            <div
              v-for="(point, idx) in guides[0].points"
              :key="idx"
              class="flex items-start space-x-3 bg-gray-800/50 rounded-lg p-4"
            >
              <span class="text-red-500 mt-0.5">✓</span>
              <span class="text-gray-300 text-sm">{{ point }}</span>
            </div>
          </div>
        </div>

        <!-- Guide 2: Safety Ratings -->
        <div class="bg-gray-900/50 border border-gray-800 rounded-xl p-8 hover:border-gray-700 transition-colors">
          <div class="flex items-start space-x-4 mb-6">
            <span class="text-4xl">{{ guides[1].icon }}</span>
            <div class="flex-1">
              <div class="flex items-center space-x-3 mb-2">
                <h3 class="text-2xl font-bold text-white">{{ guides[1].title }}</h3>
                <span class="px-2 py-1 bg-red-500/20 text-red-400 text-xs font-semibold rounded">{{ guides[1].badge }}</span>
              </div>
              <p class="text-gray-400">{{ guides[1].description }}</p>
            </div>
          </div>
          <div class="space-y-3 mb-6">
            <div
              v-for="(rating, idx) in guides[1].ratings"
              :key="idx"
              class="bg-gray-800/50 rounded-lg p-4"
            >
              <div class="flex items-center space-x-3 mb-2">
                <span :class="['font-bold text-sm', rating.color]">{{ rating.level }}</span>
              </div>
              <p class="text-gray-400 text-sm">{{ rating.desc }}</p>
            </div>
          </div>
          <div class="bg-yellow-500/5 border border-yellow-500/20 rounded-lg p-4 flex items-start space-x-3">
            <span class="text-yellow-500 text-xl">⚠️</span>
            <p class="text-yellow-200/80 text-sm">{{ guides[1].warning }}</p>
          </div>
        </div>

        <!-- Guide 3: Recommendation Categories -->
        <div class="bg-gray-900/50 border border-gray-800 rounded-xl p-8 hover:border-gray-700 transition-colors">
          <div class="flex items-start space-x-4 mb-6">
            <span class="text-4xl">{{ guides[2].icon }}</span>
            <div class="flex-1">
              <h3 class="text-2xl font-bold text-white mb-2">{{ guides[2].title }}</h3>
              <p class="text-gray-400">{{ guides[2].description }}</p>
            </div>
          </div>
          <div class="grid md:grid-cols-2 gap-4">
            <div
              v-for="(category, idx) in guides[2].categories"
              :key="idx"
              class="bg-gray-800/50 rounded-lg p-4 border border-gray-700"
            >
              <div class="flex items-center space-x-2 mb-3">
                <span class="text-2xl">{{ category.emoji }}</span>
                <div>
                  <span :class="['font-bold text-sm', category.color]">{{ category.level }}</span>
                  <span class="text-gray-500 text-sm ml-2">{{ category.label }}</span>
                </div>
              </div>
              <p class="text-gray-400 text-sm">{{ category.desc }}</p>
            </div>
          </div>
        </div>

        <!-- Guide 4: Cost Breakdown -->
        <div class="bg-gray-900/50 border border-gray-800 rounded-xl p-8 hover:border-gray-700 transition-colors">
          <div class="flex items-start space-x-4 mb-6">
            <span class="text-4xl">{{ guides[3].icon }}</span>
            <div class="flex-1">
              <h3 class="text-2xl font-bold text-white mb-2">{{ guides[3].title }}</h3>
              <p class="text-gray-400">{{ guides[3].description }}</p>
            </div>
          </div>
          <div class="grid md:grid-cols-2 gap-6">
            <div
              v-for="(cost, idx) in guides[3].costs"
              :key="idx"
              class="space-y-3"
            >
              <h4 class="text-white font-semibold text-sm">{{ cost.category }}</h4>
              <div class="space-y-2">
                <div
                  v-for="(item, itemIdx) in cost.items"
                  :key="itemIdx"
                  class="flex items-start space-x-2 text-sm"
                >
                  <span class="text-gray-500">•</span>
                  <span class="text-gray-400">{{ item }}</span>
                </div>
              </div>
            </div>
          </div>
        </div>

        <!-- Guide 5: Red Flags -->
        <div class="bg-gray-900/50 border border-gray-800 rounded-xl p-8 hover:border-gray-700 transition-colors">
          <div class="flex items-start space-x-4 mb-6">
            <span class="text-4xl">{{ guides[4].icon }}</span>
            <div class="flex-1">
              <h3 class="text-2xl font-bold text-white mb-2">{{ guides[4].title }}</h3>
              <p class="text-gray-400">{{ guides[4].description }}</p>
            </div>
          </div>
          <div class="space-y-3">
            <div
              v-for="(item, idx) in guides[4].flags"
              :key="idx"
              class="flex items-start justify-between bg-gray-800/50 rounded-lg p-4 hover:bg-gray-800/70 transition-colors"
            >
              <div class="flex items-start space-x-3 flex-1">
                <span class="text-red-500 mt-0.5">⚠</span>
                <span class="text-white text-sm font-medium">{{ item.flag }}</span>
              </div>
              <span class="text-gray-400 text-sm text-right max-w-xs">{{ item.risk }}</span>
            </div>
          </div>
        </div>
      </div>

      <!-- Bottom CTA -->
      <div class="mt-12 bg-linear-to-r from-red-500/10 to-red-600/10 border border-red-500/20 rounded-xl p-8 text-center">
        <h3 class="text-2xl font-bold text-white mb-3">Ready to Analyze Your Vehicle?</h3>
        <p class="text-gray-400 mb-6 max-w-2xl mx-auto">
          Get instant AI-powered insights, fair market pricing, and negotiation strategies tailored to the South African market
        </p>
        <button class="px-8 py-3 bg-red-500 hover:bg-red-600 text-white font-medium transition-colors duration-200">
          Start Analysis Now
        </button>
      </div>
    </div>
  </section>
</template>