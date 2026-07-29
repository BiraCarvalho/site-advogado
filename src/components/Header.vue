<script setup>
import { ref } from 'vue'
import content from '../data/content.json'

const { header } = content
const isMenuOpen = ref(false)
const isScrolled = ref(false)

if (typeof window !== 'undefined') {
  window.addEventListener('scroll', () => {
    isScrolled.value = window.scrollY > 20
  })
}

const scrollToSection = (href) => {
  isMenuOpen.value = false
  const element = document.querySelector(href)
  if (element) {
    element.scrollIntoView({ behavior: 'smooth' })
  }
}

const openWhatsApp = () => {
  if (typeof window !== 'undefined') {
    window.open(`https://wa.me/${header.contact.whatsapp}`, '_blank')
  }
}
</script>

<template>
  <header 
    class="fixed top-0 left-0 right-0 z-50 transition-all duration-300"
    :class="[
      isScrolled 
        ? 'bg-white/95 backdrop-blur-sm shadow-md py-3' 
        : 'bg-transparent py-5'
    ]"
  >
    <div class="container mx-auto px-4 sm:px-6 lg:px-8">
      <div class="flex items-center justify-between">
        <!-- Logo -->
        <a 
          href="#inicio" 
          class="flex items-center gap-3 group"
          @click.prevent="scrollToSection('#inicio')"
        >
          <div class="w-12 h-12 rounded-xl bg-primary-900 flex items-center justify-center shadow-lg group-hover:shadow-xl transition-shadow">
            <span class="text-white font-heading font-bold text-xl">R</span>
          </div>
          <div class="hidden sm:block">
            <p class="font-heading font-bold text-lg text-primary-900 leading-tight">
              {{ header.logo.text }}
            </p>
            <p class="text-xs text-neutral-500 tracking-wider uppercase">
              {{ header.logo.subtext }}
            </p>
          </div>
        </a>

        <!-- Desktop Navigation -->
        <nav class="hidden lg:flex items-center gap-8">
          <a
            v-for="item in header.nav"
            :key="item.href"
            :href="item.href"
            class="text-sm font-medium text-neutral-600 hover:text-primary-900 transition-colors relative after:absolute after:bottom-0 after:left-0 after:w-0 after:h-0.5 after:bg-primary-900 after:transition-all hover:after:w-full"
            @click.prevent="scrollToSection(item.href)"
          >
            {{ item.label }}
          </a>
        </nav>

        <!-- CTA Button -->
        <div class="hidden lg:flex items-center gap-4">
          <a
            :href="`tel:${header.contact.phone}`"
            class="text-sm text-neutral-600 hover:text-primary-900 transition-colors flex items-center gap-2"
          >
            <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M3 5a2 2 0 012-2h3.28a1 1 0 01.948.684l1.498 4.493a1 1 0 01-.502 1.21l-2.257 1.13a11.042 11.042 0 005.516 5.516l1.13-2.257a1 1 0 011.21-.502l4.493 1.498a1 1 0 01.684.949V19a2 2 0 01-2 2h-1C9.716 21 3 14.284 3 6V5z" />
            </svg>
            {{ header.contact.phone }}
          </a>
          <button
            @click="openWhatsApp"
            class="bg-primary-900 text-white px-5 py-2.5 rounded-lg text-sm font-semibold hover:bg-primary-950 transition-all shadow-lg hover:shadow-xl transform hover:-translate-y-0.5"
          >
            {{ header.cta }}
          </button>
        </div>

        <!-- Mobile Menu Button -->
        <button
          @click="isMenuOpen = !isMenuOpen"
          class="lg:hidden p-2 rounded-lg hover:bg-neutral-100 transition-colors"
          :aria-label="isMenuOpen ? 'Fechar menu' : 'Abrir menu'"
        >
          <svg
            class="w-6 h-6 text-primary-900 transition-transform"
            :class="{ 'rotate-90': isMenuOpen }"
            fill="none"
            stroke="currentColor"
            viewBox="0 0 24 24"
          >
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
      <Transition
        enter-active-class="transition-all duration-300 ease-out"
        enter-from-class="opacity-0 max-h-0"
        enter-to-class="opacity-100 max-h-96"
        leave-active-class="transition-all duration-200 ease-in"
        leave-from-class="opacity-100 max-h-96"
        leave-to-class="opacity-0 max-h-0"
      >
        <nav
          v-if="isMenuOpen"
          class="lg:hidden mt-4 pb-4 border-t border-neutral-200 overflow-hidden"
        >
          <div class="flex flex-col gap-2 pt-4">
            <a
              v-for="item in header.nav"
              :key="item.href"
              :href="item.href"
              class="px-4 py-3 text-neutral-600 hover:text-primary-900 hover:bg-neutral-50 rounded-lg transition-colors"
              @click.prevent="scrollToSection(item.href)"
            >
              {{ item.label }}
            </a>
          </div>
          <div class="flex flex-col gap-3 mt-4 px-4">
            <a
              :href="`tel:${header.contact.phone}`"
              class="flex items-center justify-center gap-2 py-3 text-neutral-600 hover:text-primary-900 border border-neutral-200 rounded-lg transition-colors"
            >
              <svg class="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M3 5a2 2 0 012-2h3.28a1 1 0 01.948.684l1.498 4.493a1 1 0 01-.502 1.21l-2.257 1.13a11.042 11.042 0 005.516 5.516l1.13-2.257a1 1 0 011.21-.502l4.493 1.498a1 1 0 01.684.949V19a2 2 0 01-2 2h-1C9.716 21 3 14.284 3 6V5z" />
              </svg>
              {{ header.contact.phone }}
            </a>
            <button
              @click="openWhatsApp"
              class="w-full bg-primary-900 text-white py-3 rounded-lg font-semibold hover:bg-primary-950 transition-colors"
            >
              {{ header.cta }}
            </button>
          </div>
        </nav>
      </Transition>
    </div>
  </header>
</template>
