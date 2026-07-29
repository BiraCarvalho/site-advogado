<script setup>
import content from '../data/content.json'

const { attendance } = content

const icons = {
  building: 'M19 21V5a2 2 0 00-2-2H7a2 2 0 00-2 2v16m14 0h2m-2 0h-5m-9 0H3m2 0h5M9 7h1m-1 4h1m4-4h1m-1 4h1m-5 10v-5a1 1 0 011-1h2a1 1 0 011 1v5m-4 0h4',
  video: 'M15 10l4.553-2.276A1 1 0 0121 8.618v6.764a1 1 0 01-1.447.894L15 14M5 18h8a2 2 0 002-2V8a2 2 0 00-2-2H5a2 2 0 00-2 2v8a2 2 0 002 2z'
}
</script>

<template>
  <section id="atendimento" class="py-20 sm:py-28 bg-white">
    <div class="container mx-auto px-4 sm:px-6 lg:px-8">
      <!-- Section Header -->
      <div class="text-center mb-16">
        <span class="inline-block text-accent-600 font-semibold text-sm tracking-wider uppercase mb-4">
          {{ attendance.sectionTitle }}
        </span>
        <h2 class="text-3xl sm:text-4xl font-heading font-bold text-primary-900 mb-4">
          {{ attendance.title }}
        </h2>
        <p class="text-lg text-neutral-600 max-w-2xl mx-auto">
          {{ attendance.subtitle }}
        </p>
      </div>

      <!-- Attendance Modes -->
      <div class="grid md:grid-cols-2 gap-8 mb-16">
        <div
          v-for="mode in attendance.modes"
          :key="mode.id"
          class="bg-gradient-to-br from-neutral-50 to-white rounded-2xl p-8 border border-neutral-100 hover:shadow-lg transition-shadow"
        >
          <!-- Icon -->
          <div class="w-14 h-14 bg-primary-900 rounded-xl flex items-center justify-center mb-6">
            <svg
              class="w-7 h-7 text-white"
              fill="none"
              stroke="currentColor"
              viewBox="0 0 24 24"
            >
              <path
                stroke-linecap="round"
                stroke-linejoin="round"
                stroke-width="2"
                :d="icons[mode.icon]"
              />
            </svg>
          </div>

          <!-- Content -->
          <h3 class="text-xl font-heading font-bold text-primary-900 mb-2">
            {{ mode.title }}
          </h3>
          <p class="text-accent-600 font-medium text-sm mb-4">
            {{ mode.location }}
          </p>

          <!-- Address (if presencial) -->
          <p
            v-if="mode.address"
            class="text-neutral-600 mb-4 flex items-start gap-2"
          >
            <svg class="w-5 h-5 text-neutral-400 mt-0.5 flex-shrink-0" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M17.657 16.657L13.414 20.9a1.998 1.998 0 01-2.827 0l-4.244-4.243a8 8 0 1111.314 0z" />
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M15 11a3 3 0 11-6 0 3 3 0 016 0z" />
            </svg>
            {{ mode.address }}
          </p>

          <!-- Features -->
          <ul class="space-y-3 mb-6">
            <li
              v-for="feature in mode.features"
              :key="feature"
              class="flex items-start gap-3 text-neutral-600"
            >
              <svg class="w-5 h-5 text-green-500 mt-0.5 flex-shrink-0" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M5 13l4 4L19 7" />
              </svg>
              {{ feature }}
            </li>
          </ul>

          <!-- Note -->
          <div class="bg-primary-50 rounded-lg p-4">
            <p class="text-sm text-primary-900">
              <svg class="w-4 h-4 inline mr-1" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M13 16h-1v-4h-1m1-4h.01M21 12a9 9 0 11-18 0 9 9 0 0118 0z" />
              </svg>
              {{ mode.note }}
            </p>
          </div>
        </div>
      </div>

      <!-- Protocol Section -->
      <div class="bg-gradient-to-br from-primary-900 to-primary-950 rounded-2xl p-8 sm:p-12">
        <div class="text-center mb-12">
          <h3 class="text-2xl font-heading font-bold text-white mb-4">
            {{ attendance.protocol.title }}
          </h3>
          <p class="text-white/70 max-w-2xl mx-auto">
            {{ attendance.protocol.subtitle }}
          </p>
        </div>

        <div class="grid sm:grid-cols-2 lg:grid-cols-4 gap-6">
          <div
            v-for="step in attendance.protocol.steps"
            :key="step.number"
            class="relative bg-white/10 backdrop-blur-sm rounded-xl p-6"
          >
            <!-- Step Number -->
            <div class="absolute -top-3 -left-3 w-10 h-10 bg-accent-500 rounded-full flex items-center justify-center">
              <span class="text-primary-900 font-bold">{{ step.number }}</span>
            </div>

            <!-- Connector Line (except last) -->
            <div
              v-if="step.number < 4"
              class="hidden lg:block absolute top-1/2 -right-3 w-6 h-0.5 bg-white/30"
            ></div>

            <h4 class="text-lg font-heading font-bold text-white mb-2 mt-2">
              {{ step.title }}
            </h4>
            <p class="text-white/70 text-sm leading-relaxed">
              {{ step.description }}
            </p>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>
