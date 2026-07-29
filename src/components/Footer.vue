<script setup>
import content from '../data/content.json'

const { footer } = content

const socialIcons = {
  linkedin: 'M16 8a6 6 0 016 6v7h-4v-7a2 2 0 00-2-2 2 2 0 00-2 2v7h-4v-7a6 6 0 016-6zM2 9h4v12H2z',
  instagram: 'M16 11.37A4 4 0 1112.63 8 4 4 0 0116 11.37zm1.5-4.87h.01M6.5 2h11A4.5 4.5 0 0122 6.5v11a4.5 4.5 0 01-4.5 4.5h-11A4.5 4.5 0 012 17.5v-11A4.5 4.5 0 016.5 2z',
  facebook: 'M18 2h-3a5 5 0 00-5 5v3H7v4h3v8h4v-8h3l1-4h-4V7a1 1 0 011-1h3z'
}
</script>

<template>
  <footer class="bg-primary-950 text-white">
    <div class="container mx-auto px-4 sm:px-6 lg:px-8">
      <!-- Main Footer Content -->
      <div class="py-16 grid md:grid-cols-2 lg:grid-cols-4 gap-12">
        <!-- Brand Column -->
        <div class="lg:col-span-2">
          <div class="flex items-center gap-3 mb-6">
            <div class="w-12 h-12 rounded-xl bg-white/10 flex items-center justify-center">
              <span class="text-white font-heading font-bold text-xl">R</span>
            </div>
            <div>
              <p class="font-heading font-bold text-lg">{{ footer.firm.name }}</p>
              <p class="text-white/60 text-sm">{{ footer.firm.oab }}</p>
            </div>
          </div>
          <p class="text-white/70 mb-6 max-w-md leading-relaxed">
            Advocacia e consultoria jurídica especializada em benefícios INSS, direito trabalhista e restituição de impostos. 
            Transparência, ética e dedicação em cada caso.
          </p>
          
          <!-- Social Links -->
          <div class="flex gap-4">
            <a
              v-for="social in footer.social"
              :key="social.platform"
              :href="social.url"
              target="_blank"
              rel="noopener noreferrer"
              class="w-10 h-10 bg-white/10 rounded-lg flex items-center justify-center hover:bg-white/20 transition-colors"
              :aria-label="social.platform"
            >
              <svg
                class="w-5 h-5"
                fill="none"
                stroke="currentColor"
                viewBox="0 0 24 24"
              >
                <path
                  stroke-linecap="round"
                  stroke-linejoin="round"
                  stroke-width="2"
                  :d="socialIcons[social.platform]"
                />
              </svg>
            </a>
          </div>
        </div>

        <!-- Contact Column -->
        <div>
          <h4 class="font-heading font-bold text-lg mb-6">Contato</h4>
          <ul class="space-y-4">
            <li class="flex items-start gap-3">
              <svg class="w-5 h-5 text-accent-400 mt-0.5" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M17.657 16.657L13.414 20.9a1.998 1.998 0 01-2.827 0l-4.244-4.243a8 8 0 1111.314 0z" />
                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M15 11a3 3 0 11-6 0 3 3 0 016 0z" />
              </svg>
              <span class="text-white/70">{{ footer.firm.address }}</span>
            </li>
            <li class="flex items-center gap-3">
              <svg class="w-5 h-5 text-accent-400" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M3 5a2 2 0 012-2h3.28a1 1 0 01.948.684l1.498 4.493a1 1 0 01-.502 1.21l-2.257 1.13a11.042 11.042 0 005.516 5.516l1.13-2.257a1 1 0 011.21-.502l4.493 1.498a1 1 0 01.684.949V19a2 2 0 01-2 2h-1C9.716 21 3 14.284 3 6V5z" />
              </svg>
              <a
                :href="`tel:${footer.firm.phone}`"
                class="text-white/70 hover:text-white transition-colors"
              >
                {{ footer.firm.phone }}
              </a>
            </li>
            <li class="flex items-center gap-3">
              <svg class="w-5 h-5 text-accent-400" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M3 8l7.89 5.26a2 2 0 002.22 0L21 8M5 19h14a2 2 0 002-2V7a2 2 0 00-2-2H5a2 2 0 00-2 2v10a2 2 0 002 2z" />
              </svg>
              <a
                :href="`mailto:${footer.firm.email}`"
                class="text-white/70 hover:text-white transition-colors"
              >
                {{ footer.firm.email }}
              </a>
            </li>
            <li class="flex items-center gap-3">
              <svg class="w-5 h-5 text-accent-400" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 12h6m-6 4h6m2 5H7a2 2 0 01-2-2V5a2 2 0 012-2h5.586a1 1 0 01.707.293l5.414 5.414a1 1 0 01.293.707V19a2 2 0 01-2 2z" />
              </svg>
              <span class="text-white/70">{{ footer.firm.cnpj }}</span>
            </li>
          </ul>
        </div>

        <!-- Links Column -->
        <div>
          <h4 class="font-heading font-bold text-lg mb-6">Links</h4>
          <ul class="space-y-3">
            <li
              v-for="link in footer.links"
              :key="link.label"
            >
              <a
                :href="link.href"
                target="_blank"
                rel="noopener noreferrer"
                class="text-white/70 hover:text-white transition-colors inline-flex items-center gap-2"
              >
                {{ link.label }}
                <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                  <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M10 6H6a2 2 0 00-2 2v10a2 2 0 002 2h10a2 2 0 002-2v-4M14 4h6m0 0v6m0-6L10 14" />
                </svg>
              </a>
            </li>
          </ul>

          <div class="mt-8">
            <h4 class="font-heading font-bold text-lg mb-4">Horário de Atendimento</h4>
            <p class="text-white/70 text-sm">
              Segunda a Sexta-feira<br />
              09:00 — 18:00
            </p>
          </div>
        </div>
      </div>

      <!-- Disclaimer -->
      <div class="border-t border-white/10 py-8">
        <div class="bg-white/5 rounded-xl p-6 mb-8">
          <h4 class="font-heading font-bold text-sm text-accent-400 mb-3 uppercase tracking-wider">
            Aviso Legal e Ético — Provimento nº 205/2021 OAB
          </h4>
          <p class="text-white/60 text-sm leading-relaxed">
            {{ footer.disclaimer }}
          </p>
        </div>
      </div>

      <!-- Copyright -->
      <div class="border-t border-white/10 py-6 text-center">
        <p class="text-white/50 text-sm">
          {{ footer.copyright }}
        </p>
      </div>
    </div>
  </footer>
</template>
