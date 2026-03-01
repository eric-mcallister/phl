<script setup>
function scrollTo(id) {
  const el = document.getElementById(id)
  if (el) el.scrollIntoView({ behavior: 'smooth', block: 'start' })
}
</script>

<template>
  <section class="hero" id="about">
    <div class="hero-bg" aria-hidden="true" />
    <div class="container hero-inner">
      <div class="hero-content">
        <div class="badge">
          <svg class="badge-icon" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
            <path d="M4.318 6.318a4.5 4.5 0 000 6.364L12 20.364l7.682-7.682a4.5 4.5 0 00-6.364-6.364L12 7.636l-1.318-1.318a4.5 4.5 0 00-6.364 0z" stroke-linecap="round" stroke-linejoin="round"/>
          </svg>
          Together. We Make a Difference.
        </div>
        <h1 class="headline">
          Change Lives,<br>
          <span class="headline-accent">One Family at a Time.</span>
        </h1>
        <p class="description">
          We believe that every child deserves to be pampered, hugged, and given lots of love. Join us here to be a part of a community where we help children thrive and achieve futures that are limitless.
        </p>
        <div class="cta-row">
          <button type="button" class="btn btn-primary" @click="scrollTo('donate')">
            Donate Now
            <svg class="btn-icon" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
              <path d="M4.318 6.318a4.5 4.5 0 000 6.364L12 20.364l7.682-7.682a4.5 4.5 0 00-6.364-6.364L12 7.636l-1.318-1.318a4.5 4.5 0 00-6.364 0z" stroke-linecap="round" stroke-linejoin="round"/>
            </svg>
          </button>
          <button type="button" class="btn btn-outline" @click="scrollTo('impact')">
            See Our Impact
            <svg class="btn-icon" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
              <path d="M19 9l-7 7-7-7" stroke-linecap="round" stroke-linejoin="round"/>
            </svg>
          </button>
        </div>
      </div>
    </div>
  </section>
</template>

<style scoped>
.hero {
  position: relative;
  overflow: hidden;
  background: linear-gradient(to bottom, var(--primary-light) 0%, var(--white) 100%);
  padding: 3rem 0 4rem;
}

@media (min-width: 1024px) {
  .hero {
    padding: 5rem 0 6rem;
  }
}

.hero-bg {
  position: absolute;
  inset: 0;
  pointer-events: none;
  opacity: 0.5;
  background: radial-gradient(ellipse 60% 50% at 50% -20%, rgba(45, 138, 94, 0.2), transparent);
}

.hero-inner {
  position: relative;
  max-width: 48rem;
  margin-left: auto;
  margin-right: auto;
  text-align: center;
}

.badge {
  display: inline-flex;
  align-items: center;
  gap: 0.5rem;
  padding: 0.375rem 1rem;
  margin-bottom: 1.5rem;
  border: 1px solid rgba(45, 138, 94, 0.3);
  border-radius: 9999px;
  background: rgba(255, 255, 255, 0.8);
  font-size: 0.875rem;
  font-weight: 500;
  color: var(--primary-dark);
}

.badge-icon {
  width: 1rem;
  height: 1rem;
  flex-shrink: 0;
}

.headline {
  margin: 0 0 1.5rem;
  font-size: 2.25rem;
  font-weight: 700;
  line-height: 1.2;
  color: var(--text);
}

@media (min-width: 640px) {
  .headline {
    font-size: 3rem;
  }
}

@media (min-width: 1024px) {
  .headline {
    font-size: 3.5rem;
  }
}

.headline-accent {
  color: var(--primary);
}

.description {
  margin: 0 auto 2.5rem;
  max-width: 36rem;
  font-size: 1.125rem;
  line-height: 1.6;
  color: var(--text-muted);
}

.cta-row {
  display: flex;
  flex-wrap: wrap;
  align-items: center;
  justify-content: center;
  gap: 1rem;
}

.btn {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  gap: 0.5rem;
  padding: 0.875rem 1.75rem;
  font-size: 1rem;
  font-weight: 600;
  border-radius: 9999px;
  cursor: pointer;
  transition: background 0.2s, color 0.2s, box-shadow 0.2s;
  border: none;
}

.btn-icon {
  width: 1.25rem;
  height: 1.25rem;
}

.btn-primary {
  background: var(--primary);
  color: var(--white);
  box-shadow: 0 10px 15px -3px rgba(45, 138, 94, 0.25);
}

.btn-primary:hover {
  background: var(--primary-dark);
  box-shadow: 0 20px 25px -5px rgba(45, 138, 94, 0.3);
}

.btn-outline {
  background: var(--white);
  color: var(--primary-dark);
  border: 2px solid var(--primary);
}

.btn-outline:hover {
  background: var(--primary-light);
}
</style>
