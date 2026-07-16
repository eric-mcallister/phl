<script setup>
const programs = [
  {
    title: 'Family Essentials',
    text: 'Diapers, clothing, and basic necessities delivered directly to families in need.',
    icon: 'M20 7h-3V6a3 3 0 00-3-3H10a3 3 0 00-3 3v1H4a1 1 0 00-1 1v11a2 2 0 002 2h14a2 2 0 002-2V8a1 1 0 00-1-1zM9 6a1 1 0 011-1h4a1 1 0 011 1v1H9V6z',
  },
  {
    title: 'Early Learning',
    text: 'Pre-school readiness programs that give young children a strong educational foundation.',
    icon: 'M12 6.042A8.967 8.967 0 006 3.75c-1.052 0-2.062.18-3 .512v14.25A8.987 8.987 0 016 18c2.305 0 4.408.867 6 2.292m0-14.25a8.966 8.966 0 016-2.292c1.052 0 2.062.18 3 .512v14.25A8.987 8.987 0 0018 18a8.967 8.967 0 00-6 2.292m0-14.25v14.25',
  },
  {
    title: 'Health & Nutrition',
    text: 'Access to medical checkups, vaccinations, and nutritious meals for children under five.',
    icon: 'M4.318 6.318a4.5 4.5 0 000 6.364L12 20.364l7.682-7.682a4.5 4.5 0 00-6.364-6.364L12 7.636l-1.318-1.318a4.5 4.5 0 00-6.364 0z',
  },
  {
    title: 'Community Support',
    text: 'Parenting resources and support groups that strengthen families from the inside out.',
    icon: 'M17 20h5v-2a4 4 0 00-3-3.87M9 20H4v-2a4 4 0 013-3.87m5-3.13a4 4 0 100-8 4 4 0 000 8zm6 0a4 4 0 10-1.13-7.84m-9.74 0A4 4 0 106 12',
  },
]
</script>

<template>
  <section id="programs" class="programs">
    <div class="container">
      <div class="section-head">
        <span class="eyebrow">Our Programs</span>
        <h2 class="section-title">How we help kids and families thrive</h2>
        <p class="section-desc">
          Every program is built to meet a real need on the ground, from a child's first diaper to their first day
          of school.
        </p>
      </div>
      <div class="programs-grid">
        <div v-for="program in programs" :key="program.title" class="program-card">
          <div class="program-icon">
            <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
              <path :d="program.icon" stroke-linecap="round" stroke-linejoin="round" />
            </svg>
          </div>
          <h3 class="program-title">{{ program.title }}</h3>
          <p class="program-text">{{ program.text }}</p>
        </div>
      </div>
    </div>
  </section>
</template>

<style scoped>
.programs {
  padding: 4rem 0;
  background: var(--primary-light);
  border-top: 1px solid var(--border);
}

@media (min-width: 1024px) {
  .programs {
    padding: 5rem 0;
  }
}

.section-head {
  max-width: 40rem;
  margin: 0 auto 3rem;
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

.section-title {
  margin: 0 0 0.75rem;
  font-size: 1.875rem;
  font-weight: 700;
  color: var(--text);
}

@media (min-width: 640px) {
  .section-title {
    font-size: 2.25rem;
  }
}

.section-desc {
  margin: 0;
  font-size: 1.0625rem;
  line-height: 1.6;
  color: var(--text-muted);
}

.programs-grid {
  display: grid;
  grid-template-columns: 1fr;
  gap: 1.5rem;
}

@media (min-width: 640px) {
  .programs-grid {
    grid-template-columns: repeat(2, 1fr);
  }
}

@media (min-width: 1024px) {
  .programs-grid {
    grid-template-columns: repeat(4, 1fr);
  }
}

.program-card {
  padding: 2rem 1.5rem;
  background: var(--white);
  border: 1px solid var(--border);
  border-radius: 1rem;
  transition: transform 0.15s, box-shadow 0.15s;
}

.program-card:hover {
  transform: translateY(-2px);
  box-shadow: 0 20px 25px -5px rgba(0, 0, 0, 0.08);
}

.program-icon {
  display: flex;
  align-items: center;
  justify-content: center;
  width: 3rem;
  height: 3rem;
  margin-bottom: 1.25rem;
  border-radius: 0.75rem;
  background: var(--primary-light);
  color: var(--primary);
}

.program-icon svg {
  width: 1.5rem;
  height: 1.5rem;
}

.program-title {
  margin: 0 0 0.5rem;
  font-size: 1.0625rem;
  font-weight: 700;
  color: var(--text);
}

.program-text {
  margin: 0;
  font-size: 0.9375rem;
  line-height: 1.6;
  color: var(--text-muted);
}
</style>
