<script setup>
defineProps({
  id: { type: String, required: true },
  title: { type: String, required: true },
})
</script>

<template>
  <section :id="id" class="placeholder-section">
    <div class="container">
      <h2 class="placeholder-title">{{ title }}</h2>
      <p class="placeholder-text">This section is under development.</p>
    </div>
  </section>
</template>

<style scoped>
.placeholder-section {
  padding: 4rem 0;
  background: var(--white);
  border-top: 1px solid var(--border);
}

.placeholder-title {
  margin: 0 0 0.5rem;
  font-size: 1.5rem;
  font-weight: 700;
  color: var(--text);
}

.placeholder-text {
  margin: 0;
  color: var(--text-muted);
}
</style>
