<script setup>
import content from '../data/content.json'

const { about } = content

const icons = {
  scale: 'M3 6l3 1m0 0l-3 9a5.002 5.002 0 006.001 0M6 7l3 9M6 7l6-2m6 2l3-1m-3 1l3 9a5.002 5.002 0 006.001 0M18 7l3 9m-3-9l-6-2m0-2v2m0 16V5m0 16H9m3 0h3',
  users: 'M12 4.354a4 4 0 110 5.292M15 21H3v-1a6 6 0 0112 0v1zm0 0h6v-1a6 6 0 00-9-5.197M13 7a4 4 0 11-8 0 4 4 0 018 0z',
  award: 'M9 12l2 2 4-4M7.835 4.697a3.42 3.42 0 001.946-.806 3.42 3.42 0 014.438 0 3.42 3.42 0 001.946.806 3.42 3.42 0 013.138 3.138 3.42 3.42 0 00.806 1.946 3.42 3.42 0 010 4.438 3.42 3.42 0 00-.806 1.946 3.42 3.42 0 01-3.138 3.138 3.42 3.42 0 00-1.946.806 3.42 3.42 0 01-4.438 0 3.42 3.42 0 00-1.946-.806 3.42 3.42 0 01-3.138-3.138 3.42 3.42 0 00-.806-1.946 3.42 3.42 0 010-4.438 3.42 3.42 0 00.806-1.946 3.42 3.42 0 013.138-3.138z'
}
</script>

<template>
  <section id="sobre" class="py-20 sm:py-28 bg-white">
    <div class="container mx-auto px-4 sm:px-6 lg:px-8">
      <!-- Section Header -->
      <div class="text-center mb-16">
        <span class="inline-block text-accent-600 font-semibold text-sm tracking-wider uppercase mb-4">
          {{ about.sectionTitle }}
        </span>
        <h2 class="text-3xl sm:text-4xl font-heading font-bold text-primary-900 mb-4">
          {{ about.title }}
        </h2>
        <p class="text-lg text-neutral-600 max-w-2xl mx-auto">
          {{ about.subtitle }}
        </p>
      </div>

      <!-- Content Grid -->
      <div class="grid lg:grid-cols-2 gap-12 items-start mb-16">
        <!-- Left Column - Description -->
        <div>
          <p class="text-lg text-neutral-700 leading-relaxed mb-6">
            {{ about.description }}
          </p>
          <div class="bg-primary-50 border-l-4 border-primary-900 p-6 rounded-r-lg">
            <p class="text-neutral-700 italic">
              "{{ about.mission }}"
            </p>
          </div>
          <p class="mt-6 text-sm text-neutral-500">
            {{ about.oabCompliance }}
          </p>
        </div>

        <!-- Right Column - Values -->
        <div class="space-y-6">
          <div
            v-for="value in about.values"
            :key="value.title"
            class="group p-6 bg-neutral-50 rounded-2xl hover:bg-primary-50 transition-colors border border-transparent hover:border-primary-100"
          >
            <div class="flex items-start gap-4">
              <div class="flex-shrink-0 w-12 h-12 bg-primary-900 rounded-xl flex items-center justify-center group-hover:bg-primary-800 transition-colors">
                <svg
                  class="w-6 h-6 text-white"
                  fill="none"
                  stroke="currentColor"
                  viewBox="0 0 24 24"
                >
                  <path
                    stroke-linecap="round"
                    stroke-linejoin="round"
                    stroke-width="2"
                    :d="icons[value.icon]"
                  />
                </svg>
              </div>
              <div>
                <h3 class="font-heading font-bold text-lg text-primary-900 mb-2">
                  {{ value.title }}
                </h3>
                <p class="text-neutral-600 leading-relaxed">
                  {{ value.description }}
                </p>
              </div>
            </div>
          </div>
        </div>
      </div>

      <!-- OAB Compliance Banner -->
      <div class="bg-gradient-to-r from-primary-900 to-primary-950 rounded-2xl p-8 text-center">
        <div class="flex items-center justify-center gap-3 mb-4">
          <svg class="w-8 h-8 text-accent-400" fill="none" stroke="currentColor" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 12l2 2 4-4m5.618-4.016A11.955 11.955 0 0112 2.944a11.955 11.955 0 01-8.618 3.04A12.02 12.02 0 003 9c0 5.591 3.824 10.29 9 11.622 5.176-1.332 9-6.03 9-11.622 0-1.042-.133-2.052-.382-3.016z" />
          </svg>
          <h3 class="text-xl font-heading font-bold text-white">Compromisso Ético OAB</h3>
        </div>
        <p class="text-white/80 max-w-3xl mx-auto">
          Este escritório opera em estrita conformidade com o Código de Ética e Disciplina da OAB e o Provimento nº 205/2021, 
          que regulamenta a comunicação e publicidade dos serviços advocatícios. Todas as informações são prestadas com 
          transparência e dentro dos limites éticos profissionais.
        </p>
      </div>
    </div>
  </section>
</template>
