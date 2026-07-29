<script setup>
import Header from './components/Header.vue'
import HeroSection from './components/HeroSection.vue'
import AboutSection from './components/AboutSection.vue'
import ServicesSection from './components/ServicesSection.vue'
import AttendanceSection from './components/AttendanceSection.vue'
import BookingSection from './components/BookingSection.vue'
import Footer from './components/Footer.vue'
</script>

<template>
  <div class="min-h-screen bg-neutral-50">
    <Header />
    <main>
      <HeroSection />
      <AboutSection />
      <ServicesSection />
      <AttendanceSection />
      <BookingSection />
    </main>
    <Footer />
  </div>
</template>
