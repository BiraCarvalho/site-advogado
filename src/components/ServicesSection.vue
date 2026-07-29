<script setup>
import { ref } from 'vue'
import content from '../data/content.json'

const { services } = content

const selectedService = ref(null)
const showModal = ref(false)
const currentStep = ref(0)
const answers = ref({})
const showResult = ref(false)

const icons = {
  shield: 'M9 12l2 2 4-4m5.618-4.016A11.955 11.955 0 0112 2.944a11.955 11.955 0 01-8.618 3.04A12.02 12.02 0 003 9c0 5.591 3.824 10.29 9 11.622 5.176-1.332 9-6.03 9-11.622 0-1.042-.133-2.052-.382-3.016z',
  briefcase: 'M21 13.255A23.931 23.931 0 0112 15c-3.183 0-6.22-.62-9-1.745M16 6V4a2 2 0 00-2-2h-4a2 2 0 00-2 2v2m4 6h.01M5 20h14a2 2 0 002-2V8a2 2 0 00-2-2H5a2 2 0 00-2 2v10a2 2 0 002 2z',
  calculator: 'M9 7h6m0 10v-3m-3 3h.01M9 17h.01M9 14h.01M12 14h.01M15 11h.01M12 11h.01M9 11h.01M7 21h10a2 2 0 002-2V5a2 2 0 00-2-2H7a2 2 0 00-2 2v14a2 2 0 002 2z'
}

const openTriage = (service) => {
  selectedService.value = service
  currentStep.value = 0
  answers.value = {}
  showResult.value = false
  showModal.value = true
}

const closeModal = () => {
  showModal.value = false
  selectedService.value = null
  currentStep.value = 0
  answers.value = {}
  showResult.value = false
}

const selectOption = (questionId, option) => {
  answers.value[questionId] = option
  if (currentStep.value < selectedService.value.triageQuestions.length - 1) {
    currentStep.value++
  } else {
    showResult.value = true
  }
}

const nextStep = () => {
  if (currentStep.value < selectedService.value.triageQuestions.length - 1) {
    currentStep.value++
  }
}

const prevStep = () => {
  if (currentStep.value > 0) {
    currentStep.value--
  }
}

const openWhatsApp = () => {
  if (typeof window !== 'undefined') {
    window.open('https://wa.me/5519998765432', '_blank')
  }
}
</script>

<template>
  <section id="servicos" class="py-20 sm:py-28 bg-neutral-50">
    <div class="container mx-auto px-4 sm:px-6 lg:px-8">
      <!-- Section Header -->
      <div class="text-center mb-16">
        <span class="inline-block text-accent-600 font-semibold text-sm tracking-wider uppercase mb-4">
          {{ services.sectionTitle }}
        </span>
        <h2 class="text-3xl sm:text-4xl font-heading font-bold text-primary-900 mb-4">
          {{ services.title }}
        </h2>
        <p class="text-lg text-neutral-600 max-w-2xl mx-auto">
          {{ services.subtitle }}
        </p>
      </div>

      <!-- Services Grid -->
      <div class="grid md:grid-cols-3 gap-8 mb-12">
        <div
          v-for="service in services.items"
          :key="service.id"
          class="group bg-white rounded-2xl p-8 shadow-sm hover:shadow-xl transition-all border border-neutral-100 hover:border-primary-100"
        >
          <!-- Icon -->
          <div class="w-14 h-14 bg-primary-900 rounded-xl flex items-center justify-center mb-6 group-hover:bg-primary-800 transition-colors">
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
                :d="icons[service.icon]"
              />
            </svg>
          </div>

          <!-- Content -->
          <h3 class="text-xl font-heading font-bold text-primary-900 mb-2">
            {{ service.title }}
          </h3>
          <p class="text-accent-600 font-medium text-sm mb-4">
            {{ service.tagline }}
          </p>
          <p class="text-neutral-600 mb-6 leading-relaxed">
            {{ service.description }}
          </p>

          <!-- Client Profile -->
          <div class="bg-neutral-50 rounded-lg p-4 mb-6">
            <p class="text-xs font-semibold text-neutral-500 uppercase tracking-wider mb-2">
              Perfil do Cliente
            </p>
            <p class="text-sm text-neutral-700">
              {{ service.clientProfile }}
            </p>
          </div>

          <!-- Pain Points -->
          <div class="mb-6">
            <p class="text-xs font-semibold text-neutral-500 uppercase tracking-wider mb-3">
              Problemas Comuns
            </p>
            <ul class="space-y-2">
              <li
                v-for="(pain, index) in service.painPoints.slice(0, 3)"
                :key="index"
                class="flex items-start gap-2 text-sm text-neutral-600"
              >
                <svg class="w-4 h-4 text-red-500 mt-0.5 flex-shrink-0" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                  <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M6 18L18 6M6 6l12 12" />
                </svg>
                {{ pain }}
              </li>
            </ul>
          </div>

          <!-- Solutions Preview -->
          <div class="mb-6">
            <p class="text-xs font-semibold text-neutral-500 uppercase tracking-wider mb-3">
              Nossas Soluções
            </p>
            <ul class="space-y-2">
              <li
                v-for="(solution, index) in service.solutions.slice(0, 3)"
                :key="index"
                class="flex items-start gap-2 text-sm text-neutral-600"
              >
                <svg class="w-4 h-4 text-green-500 mt-0.5 flex-shrink-0" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                  <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M5 13l4 4L19 7" />
                </svg>
                {{ solution }}
              </li>
            </ul>
          </div>

          <!-- CTA Button -->
          <button
            @click="openTriage(service)"
            class="w-full bg-primary-900 text-white py-3 rounded-xl font-semibold hover:bg-primary-950 transition-colors"
          >
            Fazer Triagem Online
          </button>
        </div>
      </div>
    </div>

    <!-- Triage Modal -->
    <Teleport to="body">
      <Transition
        enter-active-class="transition-all duration-300"
        enter-from-class="opacity-0"
        enter-to-class="opacity-100"
        leave-active-class="transition-all duration-200"
        leave-from-class="opacity-100"
        leave-to-class="opacity-0"
      >
        <div
          v-if="showModal"
          class="fixed inset-0 z-50 flex items-center justify-center p-4 bg-black/50 backdrop-blur-sm"
          @click.self="closeModal"
        >
          <Transition
            enter-active-class="transition-all duration-300"
            enter-from-class="scale-95 opacity-0"
            enter-to-class="scale-100 opacity-100"
            leave-active-class="transition-all duration-200"
            leave-from-class="scale-100 opacity-100"
            leave-to-class="scale-95 opacity-0"
          >
            <div
              v-if="showModal"
              class="bg-white rounded-2xl shadow-2xl max-w-lg w-full max-h-[90vh] overflow-hidden"
            >
              <!-- Modal Header -->
              <div class="bg-primary-900 text-white p-6">
                <div class="flex items-center justify-between">
                  <div>
                    <h3 class="text-xl font-heading font-bold">{{ selectedService?.title }}</h3>
                    <p class="text-white/70 text-sm mt-1">Triagem Online</p>
                  </div>
                  <button
                    @click="closeModal"
                    class="p-2 hover:bg-white/10 rounded-lg transition-colors"
                  >
                    <svg class="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                      <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M6 18L18 6M6 6l12 12" />
                    </svg>
                  </button>
                </div>

                <!-- Progress Bar -->
                <div class="mt-4">
                  <div class="flex justify-between text-xs text-white/60 mb-2">
                    <span>Pergunta {{ currentStep + 1 }} de {{ selectedService?.triageQuestions?.length }}</span>
                    <span>{{ Math.round(((currentStep + 1) / selectedService?.triageQuestions?.length) * 100) }}%</span>
                  </div>
                  <div class="h-2 bg-white/20 rounded-full overflow-hidden">
                    <div
                      class="h-full bg-accent-400 transition-all duration-300"
                      :style="{ width: `${((currentStep + 1) / selectedService?.triageQuestions?.length) * 100}%` }"
                    ></div>
                  </div>
                </div>
              </div>

              <!-- Modal Body -->
              <div class="p-6">
                <div v-if="!showResult">
                  <h4 class="text-lg font-semibold text-primary-900 mb-6">
                    {{ selectedService?.triageQuestions?.[currentStep]?.question }}
                  </h4>

                  <div class="space-y-3">
                    <button
                      v-for="option in selectedService?.triageQuestions?.[currentStep]?.options"
                      :key="option"
                      @click="selectOption(selectedService.triageQuestions[currentStep].id, option)"
                      class="w-full text-left p-4 rounded-xl border-2 transition-all"
                      :class="[
                        answers[selectedService.triageQuestions[currentStep].id] === option
                          ? 'border-primary-900 bg-primary-50'
                          : 'border-neutral-200 hover:border-primary-200 hover:bg-neutral-50'
                      ]"
                    >
                      {{ option }}
                    </button>
                  </div>

                  <!-- Navigation -->
                  <div class="flex gap-3 mt-6">
                    <button
                      v-if="currentStep > 0"
                      @click="prevStep"
                      class="flex-1 py-3 border-2 border-neutral-200 rounded-xl font-semibold text-neutral-600 hover:bg-neutral-50 transition-colors"
                    >
                      Anterior
                    </button>
                    <button
                      v-if="currentStep < selectedService?.triageQuestions?.length - 1"
                      @click="nextStep"
                      :disabled="!answers[selectedService?.triageQuestions?.[currentStep]?.id]"
                      class="flex-1 py-3 bg-primary-900 text-white rounded-xl font-semibold hover:bg-primary-950 transition-colors disabled:opacity-50 disabled:cursor-not-allowed"
                    >
                      Próxima
                    </button>
                  </div>
                </div>

                <!-- Result -->
                <div v-else class="text-center">
                  <div class="w-16 h-16 bg-green-100 rounded-full flex items-center justify-center mx-auto mb-4">
                    <svg class="w-8 h-8 text-green-600" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                      <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M5 13l4 4L19 7" />
                    </svg>
                  </div>
                  <h4 class="text-xl font-heading font-bold text-primary-900 mb-2">
                    Triagem Concluída!
                  </h4>
                  <p class="text-neutral-600 mb-6">
                    Com base nas suas respostas, recomendamos uma análise mais aprofundada do seu caso. 
                    Entre em contato para uma primeira entrevista gratuita.
                  </p>
                  <div class="bg-neutral-50 rounded-xl p-4 mb-6 text-left">
                    <p class="text-sm font-semibold text-neutral-500 mb-2">Suas respostas:</p>
                    <ul class="space-y-2">
                      <li
                        v-for="(answer, key) in answers"
                        :key="key"
                        class="text-sm text-neutral-700"
                      >
                        <span class="font-medium">{{ answer }}</span>
                      </li>
                    </ul>
                  </div>
                  <button
                    @click="openWhatsApp"
                    class="w-full bg-accent-500 text-primary-900 py-3 rounded-xl font-bold hover:bg-accent-400 transition-colors"
                  >
                    Falar com um Advogado
                  </button>
                </div>
              </div>
            </div>
          </Transition>
        </div>
      </Transition>
    </Teleport>
  </section>
</template>
