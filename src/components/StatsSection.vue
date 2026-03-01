<script setup>
const stats = [
  { value: '50,000+', label: 'Lives Changed' },
  { value: '120+', label: 'Communities' },
  { value: '15', label: 'Countries' },
  { value: '$10M+', label: 'Raised' },
]
</script>

<template>
  <section class="stats">
    <div class="container">
      <div class="stats-grid">
        <div v-for="(stat, i) in stats" :key="i" class="stat">
          <div class="stat-value">{{ stat.value }}</div>
          <div class="stat-label">{{ stat.label }}</div>
        </div>
      </div>
    </div>
  </section>
</template>

<style scoped>
.stats {
  padding: 2rem 0;
  border-top: 1px solid var(--border);
}

.stats-grid {
  display: grid;
  grid-template-columns: repeat(2, 1fr);
  gap: 2rem;
  text-align: center;
}

@media (min-width: 640px) {
  .stats-grid {
    grid-template-columns: repeat(4, 1fr);
  }
}

.stat-value {
  font-size: 1.875rem;
  font-weight: 700;
  color: var(--primary);
  line-height: 1.2;
}

@media (min-width: 1024px) {
  .stat-value {
    font-size: 2.25rem;
  }
}

.stat-label {
  margin-top: 0.25rem;
  font-size: 0.875rem;
  color: var(--text-muted);
}
</style>
