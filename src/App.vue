<script setup>
import AppHeader from './components/AppHeader.vue'
import HeroSection from './components/HeroSection.vue'
import StatsSection from './components/StatsSection.vue'
import ImageSection from './components/ImageSection.vue'
import SectionPlaceholder from './components/SectionPlaceholder.vue'
import DonateSection from './components/DonateSection.vue'
</script>

<template>
  <div class="app">
    <AppHeader />
    <main>
      <HeroSection />
      <StatsSection />
      <ImageSection />
      <SectionPlaceholder id="mission" title="Mission" />
      <SectionPlaceholder id="programs" title="Programs" />
      <SectionPlaceholder id="impact" title="Impact" />
      <SectionPlaceholder id="stories" title="Stories" />
      <SectionPlaceholder id="get-involved" title="Get Involved" />
      <DonateSection />
      <SectionPlaceholder id="blog" title="Blog" />
      <SectionPlaceholder id="contact" title="Contact" />
    </main>
  </div>
</template>

<style scoped>
.app {
  min-height: 100vh;
}

main {
  padding-bottom: 2rem;
}
</style>
