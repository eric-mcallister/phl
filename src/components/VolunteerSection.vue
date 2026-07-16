<script setup>
import { ref } from 'vue'

const email = ref('')
const submitted = ref(false)

function handleSubmit() {
  if (!email.value) return
  submitted.value = true
  email.value = ''
}

const ways = [
  'Community essentials drives',
  'Mentorship & tutoring programs',
  'Event & fundraiser support',
]
</script>

<template>
  <section id="volunteer" class="volunteer">
    <div class="container volunteer-inner">
      <div class="volunteer-copy">
        <span class="eyebrow">Volunteer</span>
        <h2 class="volunteer-title">Make a hands-on difference</h2>
        <p class="volunteer-text">
          Want to make a hands-on difference? We're always looking for volunteers to help with community drives,
          mentorship programs, and event support. Whether you have an afternoon or a few hours a week, there's a
          place for you here.
        </p>
        <ul class="ways-list">
          <li v-for="way in ways" :key="way">
            <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
              <path d="M5 13l4 4L19 7" stroke-linecap="round" stroke-linejoin="round" />
            </svg>
            {{ way }}
          </li>
        </ul>
      </div>
      <div class="signup-card">
        <template v-if="!submitted">
          <h3 class="signup-title">Get volunteer opportunities</h3>
          <p class="signup-desc">Sign up below to learn about upcoming opportunities near you.</p>
          <form class="signup-form" @submit.prevent="handleSubmit">
            <input
              v-model="email"
              type="email"
              required
              placeholder="you@example.com"
              class="signup-input"
              aria-label="Email address"
            />
            <button type="submit" class="signup-btn">Sign Me Up</button>
          </form>
        </template>
        <template v-else>
          <div class="signup-success">
            <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
              <path d="M5 13l4 4L19 7" stroke-linecap="round" stroke-linejoin="round" />
            </svg>
            <h3 class="signup-title">Thank you!</h3>
            <p class="signup-desc">We'll be in touch with volunteer opportunities soon.</p>
          </div>
        </template>
      </div>
    </div>
  </section>
</template>

<style scoped>
.volunteer {
  padding: 4rem 0;
  background: var(--white);
  border-top: 1px solid var(--border);
}

@media (min-width: 1024px) {
  .volunteer {
    padding: 5rem 0;
  }
}

.volunteer-inner {
  display: grid;
  grid-template-columns: 1fr;
  gap: 3rem;
  align-items: start;
}

@media (min-width: 1024px) {
  .volunteer-inner {
    grid-template-columns: 1.1fr 0.9fr;
    gap: 4rem;
    align-items: center;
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

.volunteer-title {
  margin: 0 0 1rem;
  font-size: 1.875rem;
  font-weight: 700;
  color: var(--text);
}

@media (min-width: 640px) {
  .volunteer-title {
    font-size: 2.25rem;
  }
}

.volunteer-text {
  margin: 0;
  font-size: 1.0625rem;
  line-height: 1.7;
  color: var(--text-muted);
}

.ways-list {
  list-style: none;
  margin: 1.75rem 0 0;
  padding: 0;
  display: grid;
  gap: 0.75rem;
}

.ways-list li {
  display: flex;
  align-items: center;
  gap: 0.625rem;
  font-size: 0.9375rem;
  font-weight: 500;
  color: var(--text);
}

.ways-list svg {
  width: 1.25rem;
  height: 1.25rem;
  flex-shrink: 0;
  color: var(--primary);
}

.signup-card {
  padding: 2rem;
  background: var(--primary-light);
  border: 1px solid var(--border);
  border-radius: 1rem;
  text-align: center;
}

.signup-title {
  margin: 0 0 0.5rem;
  font-size: 1.25rem;
  font-weight: 700;
  color: var(--text);
}

.signup-desc {
  margin: 0 0 1.5rem;
  font-size: 0.9375rem;
  color: var(--text-muted);
}

.signup-form {
  display: flex;
  flex-direction: column;
  gap: 0.75rem;
}

.signup-input {
  padding: 0.75rem 1rem;
  font-size: 1rem;
  border: 1px solid var(--border);
  border-radius: 0.5rem;
  font-family: inherit;
  background: var(--white);
  color: var(--text);
}

.signup-input:focus {
  outline: 2px solid var(--primary);
  outline-offset: 1px;
}

.signup-btn {
  padding: 0.75rem 1.5rem;
  font-size: 1rem;
  font-weight: 600;
  color: var(--white);
  background: var(--primary);
  border: none;
  border-radius: 9999px;
  cursor: pointer;
  transition: background 0.2s;
}

.signup-btn:hover {
  background: var(--primary-dark);
}

.signup-success svg {
  width: 2.5rem;
  height: 2.5rem;
  margin-bottom: 0.75rem;
  color: var(--primary);
}
</style>
