<template>
  <v-app>
    <Header />
    <v-main>
      <HeroSection />
      <ServicesSection />
      <AboutSection />
      <CTASection />
    </v-main>
    <Footer />
  </v-app>
</template>

<script setup>
import Header from '../components/Header.vue'
import Footer from '../components/Footer.vue'
import HeroSection from '../components/HeroSection.vue'
import ServicesSection from '../components/ServicesSection.vue'
import AboutSection from '../components/AboutSection.vue'
import CTASection from '../components/CTASection.vue'
</script>

<style scoped>
v-main{background:var(--v-theme-background)}
</style>
