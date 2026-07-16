<script setup>
import AppHeader from './components/AppHeader.vue'
import HeroSection from './components/HeroSection.vue'
import StatsSection from './components/StatsSection.vue'
import ImageSection from './components/ImageSection.vue'
import MissionSection from './components/MissionSection.vue'
import ProgramsSection from './components/ProgramsSection.vue'
import ImpactSection from './components/ImpactSection.vue'
// import StoriesSection from './components/StoriesSection.vue'
import VolunteerSection from './components/VolunteerSection.vue'
// import DonateSection from './components/DonateSection.vue'
// import BlogSection from './components/BlogSection.vue'
import ContactSection from './components/ContactSection.vue'
</script>

<template>
  <div class="app">
    <AppHeader />
    <main>
      <HeroSection />
      <StatsSection />
      <ImageSection />
      <MissionSection />
      <ProgramsSection />
      <ImpactSection />
      <!-- <StoriesSection /> -->
      <VolunteerSection />
      <!-- <DonateSection /> -->
      <!-- <BlogSection /> -->
      <ContactSection />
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
