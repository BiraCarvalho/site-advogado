<script setup>
import { ref } from 'vue'
import content from '../data/content.json'

const { booking } = content

const formData = ref({})
const isSubmitting = ref(false)
const submitSuccess = ref(false)
const submitError = ref(false)

// Initialize form data
booking.form.fields.forEach(field => {
  formData.value[field.id] = ''
})

const handleSubmit = async () => {
  isSubmitting.value = true
  submitError.value = false
  
  // Simulate form submission
  await new Promise(resolve => setTimeout(resolve, 1500))
  
  // In production, this would send data to a backend
  console.log('Form submitted:', formData.value)
  
  isSubmitting.value = false
  submitSuccess.value = true
  
  // Reset form after 5 seconds
  setTimeout(() => {
    submitSuccess.value = false
    formData.value = {}
    booking.form.fields.forEach(field => {
      formData.value[field.id] = ''
    })
  }, 5000)
}

const openWhatsApp = () => {
  if (typeof window !== 'undefined') {
    window.open('https://wa.me/5519998765432', '_blank')
  }
}
</script>

<template>
  <section id="contato" class="py-20 sm:py-28 bg-neutral-50">
    <div class="container mx-auto px-4 sm:px-6 lg:px-8">
      <!-- Section Header -->
      <div class="text-center mb-16">
        <span class="inline-block text-accent-600 font-semibold text-sm tracking-wider uppercase mb-4">
          {{ booking.sectionTitle }}
        </span>
        <h2 class="text-3xl sm:text-4xl font-heading font-bold text-primary-900 mb-4">
          {{ booking.title }}
        </h2>
        <p class="text-lg text-neutral-600 max-w-2xl mx-auto">
          {{ booking.subtitle }}
        </p>
      </div>

      <div class="grid lg:grid-cols-2 gap-12 max-w-6xl mx-auto">
        <!-- Form Column -->
        <div class="bg-white rounded-2xl shadow-sm p-8 border border-neutral-100">
          <form @submit.prevent="handleSubmit" class="space-y-6">
            <div
              v-for="field in booking.form.fields"
              :key="field.id"
            >
              <label
                :for="field.id"
                class="block text-sm font-semibold text-neutral-700 mb-2"
              >
                {{ field.label }}
                <span v-if="field.required" class="text-red-500">*</span>
              </label>

              <!-- Text Input -->
              <input
                v-if="field.type === 'text' || field.type === 'email' || field.type === 'tel'"
                :id="field.id"
                v-model="formData[field.id]"
                :type="field.type"
                :placeholder="field.placeholder"
                :required="field.required"
                class="w-full px-4 py-3 rounded-xl border border-neutral-200 focus:border-primary-500 focus:ring-2 focus:ring-primary-500/20 outline-none transition-all"
              />

              <!-- Select -->
              <select
                v-else-if="field.type === 'select'"
                :id="field.id"
                v-model="formData[field.id]"
                :required="field.required"
                class="w-full px-4 py-3 rounded-xl border border-neutral-200 focus:border-primary-500 focus:ring-2 focus:ring-primary-500/20 outline-none transition-all bg-white"
              >
                <option
                  v-for="option in field.options"
                  :key="option.value"
                  :value="option.value"
                >
                  {{ option.label }}
                </option>
              </select>

              <!-- Textarea -->
              <textarea
                v-else-if="field.type === 'textarea'"
                :id="field.id"
                v-model="formData[field.id]"
                :placeholder="field.placeholder"
                :required="field.required"
                rows="4"
                class="w-full px-4 py-3 rounded-xl border border-neutral-200 focus:border-primary-500 focus:ring-2 focus:ring-primary-500/20 outline-none transition-all resize-none"
              ></textarea>
            </div>

            <!-- Submit Button -->
            <button
              type="submit"
              :disabled="isSubmitting"
              class="w-full bg-primary-900 text-white py-4 rounded-xl font-bold text-lg hover:bg-primary-950 transition-all disabled:opacity-50 disabled:cursor-not-allowed flex items-center justify-center gap-3"
            >
              <svg
                v-if="isSubmitting"
                class="w-5 h-5 animate-spin"
                fill="none"
                viewBox="0 0 24 24"
              >
                <circle
                  class="opacity-25"
                  cx="12"
                  cy="12"
                  r="10"
                  stroke="currentColor"
                  stroke-width="4"
                ></circle>
                <path
                  class="opacity-75"
                  fill="currentColor"
                  d="M4 12a8 8 0 018-8V0C5.373 0 0 5.373 0 12h4zm2 5.291A7.962 7.962 0 014 12H0c0 3.042 1.135 5.824 3 7.938l3-2.647z"
                ></path>
              </svg>
              <span v-if="isSubmitting">Enviando...</span>
              <span v-else>{{ booking.form.submitText }}</span>
            </button>

            <!-- Success Message -->
            <Transition
              enter-active-class="transition-all duration-300"
              enter-from-class="opacity-0 -translate-y-2"
              enter-to-class="opacity-100 translate-y-0"
            >
              <div
                v-if="submitSuccess"
                class="bg-green-50 border border-green-200 rounded-xl p-4 flex items-start gap-3"
              >
                <svg class="w-5 h-5 text-green-600 mt-0.5" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                  <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M5 13l4 4L19 7" />
                </svg>
                <p class="text-green-700">{{ booking.form.successMessage }}</p>
              </div>
            </Transition>

            <!-- Error Message -->
            <Transition
              enter-active-class="transition-all duration-300"
              enter-from-class="opacity-0 -translate-y-2"
              enter-to-class="opacity-100 translate-y-0"
            >
              <div
                v-if="submitError"
                class="bg-red-50 border border-red-200 rounded-xl p-4 flex items-start gap-3"
              >
                <svg class="w-5 h-5 text-red-600 mt-0.5" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                  <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M6 18L18 6M6 6l12 12" />
                </svg>
                <p class="text-red-700">Ocorreu um erro ao enviar. Por favor, tente novamente ou entre em contato pelo WhatsApp.</p>
              </div>
            </Transition>
          </form>
        </div>

        <!-- Calendar & Info Column -->
        <div class="space-y-8">
          <!-- Calendar Info -->
          <div class="bg-white rounded-2xl shadow-sm p-8 border border-neutral-100">
            <h3 class="text-xl font-heading font-bold text-primary-900 mb-4">
              {{ booking.calendar.title }}
            </h3>
            <p class="text-neutral-600 mb-6">
              {{ booking.calendar.description }}
            </p>

            <div class="space-y-3">
              <div
                v-for="slot in booking.calendar.availableSlots"
                :key="slot"
                class="flex items-center gap-3 p-3 bg-neutral-50 rounded-lg"
              >
                <svg class="w-5 h-5 text-primary-900" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                  <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 8v4l3 3m6-3a9 9 0 11-18 0 9 9 0 0118 0z" />
                </svg>
                <span class="text-neutral-700">{{ slot }}</span>
              </div>
            </div>
          </div>

          <!-- Quick Contact -->
          <div class="bg-gradient-to-br from-primary-900 to-primary-950 rounded-2xl p-8 text-center">
            <h3 class="text-xl font-heading font-bold text-white mb-4">
              Prefere falar agora?
            </h3>
            <p class="text-white/70 mb-6">
              Entre em contato diretamente pelo WhatsApp para atendimento imediato.
            </p>
            <button
              @click="openWhatsApp"
              class="w-full bg-accent-500 text-primary-900 py-4 rounded-xl font-bold text-lg hover:bg-accent-400 transition-all flex items-center justify-center gap-3"
            >
              <svg class="w-6 h-6" fill="currentColor" viewBox="0 0 24 24">
                <path d="M17.472 14.382c-.297-.149-1.758-.867-2.03-.967-.273-.099-.471-.148-.67.15-.197.297-.767.966-.94 1.164-.173.199-.347.223-.644.075-.297-.15-1.255-.463-2.39-1.475-.883-.788-1.48-1.761-1.653-2.059-.173-.297-.018-.458.13-.606.134-.133.298-.347.446-.52.149-.174.198-.298.298-.497.099-.198.05-.371-.025-.52-.075-.149-.669-1.612-.916-2.207-.242-.579-.487-.5-.669-.51-.173-.008-.371-.01-.57-.01-.198 0-.52.074-.792.372-.272.297-1.04 1.016-1.04 2.479 0 1.462 1.065 2.875 1.213 3.074.149.198 2.096 3.2 5.077 4.487.709.306 1.262.489 1.694.625.712.227 1.36.195 1.871.118.571-.085 1.758-.719 2.006-1.413.248-.694.248-1.289.173-1.413-.074-.124-.272-.198-.57-.347m-5.421 7.403h-.004a9.87 9.87 0 01-5.031-1.378l-.361-.214-3.741.982.998-3.648-.235-.374a9.86 9.86 0 01-1.51-5.26c.001-5.45 4.436-9.884 9.888-9.884 2.64 0 5.122 1.03 6.988 2.898a9.825 9.825 0 012.893 6.994c-.003 5.45-4.437 9.884-9.885 9.884m8.413-18.297A11.815 11.815 0 0012.05 0C5.495 0 .16 5.335.157 11.892c0 2.096.547 4.142 1.588 5.945L.057 24l6.305-1.654a11.882 11.882 0 005.683 1.448h.005c6.554 0 11.89-5.335 11.893-11.893a11.821 11.821 0 00-3.48-8.413z"/>
              </svg>
              Chamar no WhatsApp
            </button>
          </div>

          <!-- Additional Info -->
          <div class="bg-white rounded-2xl shadow-sm p-8 border border-neutral-100">
            <h3 class="text-lg font-heading font-bold text-primary-900 mb-4">
              Informações Importantes
            </h3>
            <ul class="space-y-3 text-sm text-neutral-600">
              <li class="flex items-start gap-3">
                <svg class="w-5 h-5 text-accent-600 mt-0.5" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                  <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M13 16h-1v-4h-1m1-4h.01M21 12a9 9 0 11-18 0 9 9 0 0118 0z" />
                </svg>
                A primeira entrevista é gratuita e sem compromisso.
              </li>
              <li class="flex items-start gap-3">
                <svg class="w-5 h-5 text-accent-600 mt-0.5" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                  <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M13 16h-1v-4h-1m1-4h.01M21 12a9 9 0 11-18 0 9 9 0 0118 0z" />
                </svg>
                Respondemos em até 24 horas úteis.
              </li>
              <li class="flex items-start gap-3">
                <svg class="w-5 h-5 text-accent-600 mt-0.5" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                  <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M13 16h-1v-4h-1m1-4h.01M21 12a9 9 0 11-18 0 9 9 0 0118 0z" />
                </svg>
                Todos os dados são tratados com sigilo profissional.
              </li>
            </ul>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>
