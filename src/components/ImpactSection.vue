<script setup>
const highlights = [
  { value: '6 AM – 6:30 PM', label: 'Hours built around real work schedules, not against them' },
  { value: '45+ min', label: 'Active outdoor and free-play time built into every day' },
  { value: '300+', label: 'Local families who call us their village' },
]

function scrollToPrograms() {
  const el = document.getElementById('programs')
  if (el) el.scrollIntoView({ behavior: 'smooth', block: 'start' })
}
</script>

<template>
  <section id="impact" class="impact">
    <div class="container impact-inner">
      <div class="impact-copy">
        <span class="eyebrow">Our Impact</span>
        <h2 class="impact-title">Rooted right here in our community</h2>
        <p class="impact-text">
          We know that finding a safe, caring place for your child while you're at work is one of the hardest parts
          of parenting. That's why we built a space local families can count on — with hours that fit real
          schedules, facilities designed to keep kids moving and active, and caregivers who know every child by
          name. Our impact isn't measured in miles traveled; it's measured in the trust families place in us every
          single day.
        </p>
        <button type="button" class="impact-cta" @click="scrollToPrograms">
          See Our Programs
          <svg class="cta-icon" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
            <path d="M17 8l4 4m0 0l-4 4m4-4H3" stroke-linecap="round" stroke-linejoin="round" />
          </svg>
        </button>
      </div>
      <div class="impact-highlights">
        <div v-for="item in highlights" :key="item.label" class="highlight">
          <div class="highlight-value">{{ item.value }}</div>
          <div class="highlight-label">{{ item.label }}</div>
        </div>
      </div>
    </div>
  </section>
</template>

<style scoped>
.impact {
  padding: 4rem 0;
  background: var(--white);
  border-top: 1px solid var(--border);
}

@media (min-width: 1024px) {
  .impact {
    padding: 5rem 0;
  }
}

.impact-inner {
  display: grid;
  grid-template-columns: 1fr;
  gap: 3rem;
  align-items: center;
}

@media (min-width: 1024px) {
  .impact-inner {
    grid-template-columns: 1.1fr 0.9fr;
    gap: 4rem;
  }
}

.eyebrow {
  display: inline-block;
  margin-bottom: 0.75rem;
  font-size: 0.875rem;
  font-weight: 600;
  letter-spacing: 0.05em;
  text-transform: uppercase;
  color: var(--primary);
}

.impact-title {
  margin: 0 0 1rem;
  font-size: 1.875rem;
  font-weight: 700;
  color: var(--text);
}

@media (min-width: 640px) {
  .impact-title {
    font-size: 2.25rem;
  }
}

.impact-text {
  margin: 0;
  font-size: 1.0625rem;
  line-height: 1.7;
  color: var(--text-muted);
}

.impact-cta {
  display: inline-flex;
  align-items: center;
  gap: 0.5rem;
  margin-top: 1.75rem;
  padding: 0.875rem 1.75rem;
  font-size: 1rem;
  font-weight: 600;
  color: var(--white);
  background: var(--primary);
  border: none;
  border-radius: 9999px;
  cursor: pointer;
  transition: background 0.2s;
}

.impact-cta:hover {
  background: var(--primary-dark);
}

.cta-icon {
  width: 1.25rem;
  height: 1.25rem;
}

.impact-highlights {
  display: grid;
  gap: 1.25rem;
}

.highlight {
  padding: 1.5rem 1.75rem;
  background: var(--primary-light);
  border-radius: 1rem;
  border: 1px solid var(--border);
}

.highlight-value {
  font-size: 1.75rem;
  font-weight: 700;
  color: var(--primary);
}

.highlight-label {
  margin-top: 0.25rem;
  font-size: 0.9375rem;
  color: var(--text-muted);
}
</style>
