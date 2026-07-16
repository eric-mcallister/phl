<script setup>
const pillars = [
  {
    label: 'Care',
    text: 'Meeting immediate needs with dignity — food, clothing, and medical support.',
    icon: 'M4.318 6.318a4.5 4.5 0 000 6.364L12 20.364l7.682-7.682a4.5 4.5 0 00-6.364-6.364L12 7.636l-1.318-1.318a4.5 4.5 0 00-6.364 0z',
  },
  {
    label: 'Stability',
    text: 'Building consistent, long-term programs families can rely on year after year.',
    icon: 'M3 12l9-9 9 9M5 10v10a1 1 0 001 1h4a1 1 0 001-1v-4a1 1 0 011-1h2a1 1 0 011 1v4a1 1 0 001 1h4a1 1 0 001-1V10',
  },
  {
    label: 'Opportunity',
    text: 'Creating pathways to education and self-sufficiency that outlast any single donation.',
    icon: 'M11.049 2.927c.3-.921 1.603-.921 1.902 0l1.519 4.674a1 1 0 00.95.69h4.914c.969 0 1.371 1.24.588 1.81l-3.976 2.888a1 1 0 00-.363 1.118l1.518 4.674c.3.922-.755 1.688-1.538 1.118l-3.976-2.888a1 1 0 00-1.176 0l-3.976 2.888c-.783.57-1.838-.196-1.539-1.118l1.519-4.674a1 1 0 00-.363-1.118l-3.976-2.888c-.783-.57-.38-1.81.588-1.81h4.914a1 1 0 00.951-.69l1.519-4.674z',
  },
]
</script>

<template>
  <section id="mission" class="mission">
    <div class="container mission-inner">
      <span class="eyebrow">Our Mission</span>
      <h2 class="mission-title">Every child deserves a chance to thrive</h2>
      <p class="mission-text">
        Our mission is to surround every child with the care, stability, and opportunity they need to thrive. We
        partner with local communities to provide essentials — food, clothing, school supplies, and medical care —
        while building long-term programs that help families build a better future. We believe lasting change
        happens when a community leads its own transformation, and we're here to walk alongside them every step of
        the way.
      </p>
      <div class="pillars">
        <div v-for="pillar in pillars" :key="pillar.label" class="pillar">
          <div class="pillar-icon">
            <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
              <path :d="pillar.icon" stroke-linecap="round" stroke-linejoin="round" />
            </svg>
          </div>
          <h3 class="pillar-label">{{ pillar.label }}</h3>
          <p class="pillar-text">{{ pillar.text }}</p>
        </div>
      </div>
    </div>
  </section>
</template>

<style scoped>
.mission {
  padding: 4rem 0;
  background: var(--white);
  border-top: 1px solid var(--border);
}

@media (min-width: 1024px) {
  .mission {
    padding: 5rem 0;
  }
}

.mission-inner {
  max-width: 48rem;
  margin: 0 auto;
  text-align: center;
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

.mission-title {
  margin: 0 0 1.25rem;
  font-size: 1.875rem;
  font-weight: 700;
  color: var(--text);
}

@media (min-width: 640px) {
  .mission-title {
    font-size: 2.25rem;
  }
}

.mission-text {
  margin: 0;
  font-size: 1.125rem;
  line-height: 1.7;
  color: var(--text-muted);
}

.pillars {
  display: grid;
  grid-template-columns: 1fr;
  gap: 2rem;
  margin-top: 3rem;
  text-align: left;
}

@media (min-width: 640px) {
  .pillars {
    grid-template-columns: repeat(3, 1fr);
  }
}

.pillar-icon {
  display: flex;
  align-items: center;
  justify-content: center;
  width: 3rem;
  height: 3rem;
  margin-bottom: 1rem;
  border-radius: 9999px;
  background: var(--primary-light);
  color: var(--primary);
}

.pillar-icon svg {
  width: 1.5rem;
  height: 1.5rem;
}

.pillar-label {
  margin: 0 0 0.375rem;
  font-size: 1.0625rem;
  font-weight: 700;
  color: var(--text);
}

.pillar-text {
  margin: 0;
  font-size: 0.9375rem;
  line-height: 1.6;
  color: var(--text-muted);
}
</style>
