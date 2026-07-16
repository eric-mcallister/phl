<script setup>
import { ref } from 'vue'

const form = ref({ name: '', email: '', message: '' })
const submitted = ref(false)

function handleSubmit() {
  if (!form.value.name || !form.value.email || !form.value.message) return
  submitted.value = true
  form.value = { name: '', email: '', message: '' }
}

const contactInfo = [
  {
    label: 'Email',
    value: 'hello@pampershugsluvs.org',
    icon: 'M3 8l7.89 5.26a2 2 0 002.22 0L21 8M5 19h14a2 2 0 002-2V7a2 2 0 00-2-2H5a2 2 0 00-2 2v10a2 2 0 002 2z',
  },
  {
    label: 'Response time',
    value: 'Within 1–2 business days',
    icon: 'M12 8v4l3 3m6-3a9 9 0 11-18 0 9 9 0 0118 0z',
  },
]
</script>

<template>
  <section id="contact" class="contact">
    <div class="container contact-inner">
      <div class="contact-copy">
        <span class="eyebrow">Contact</span>
        <h2 class="contact-title">We'd love to hear from you</h2>
        <p class="contact-text">
          Have questions about our programs, partnerships, or how to get involved? We'd love to hear from you. Reach
          out using the form or email us directly — our team typically responds within 1–2 business days.
        </p>
        <ul class="contact-list">
          <li v-for="item in contactInfo" :key="item.label">
            <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
              <path :d="item.icon" stroke-linecap="round" stroke-linejoin="round" />
            </svg>
            <div>
              <div class="contact-label">{{ item.label }}</div>
              <div class="contact-value">{{ item.value }}</div>
            </div>
          </li>
        </ul>
      </div>

      <div class="contact-form-card">
        <template v-if="!submitted">
          <form class="contact-form" @submit.prevent="handleSubmit">
            <div class="field">
              <label for="contact-name">Name</label>
              <input id="contact-name" v-model="form.name" type="text" required placeholder="Jane Doe" />
            </div>
            <div class="field">
              <label for="contact-email">Email</label>
              <input id="contact-email" v-model="form.email" type="email" required placeholder="you@example.com" />
            </div>
            <div class="field">
              <label for="contact-message">Message</label>
              <textarea
                id="contact-message"
                v-model="form.message"
                required
                rows="4"
                placeholder="How can we help?"
              ></textarea>
            </div>
            <button type="submit" class="contact-submit">Send Message</button>
          </form>
        </template>
        <template v-else>
          <div class="contact-success">
            <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
              <path d="M5 13l4 4L19 7" stroke-linecap="round" stroke-linejoin="round" />
            </svg>
            <h3>Message sent!</h3>
            <p>Thanks for reaching out — we'll get back to you within 1–2 business days.</p>
          </div>
        </template>
      </div>
    </div>
  </section>
</template>

<style scoped>
.contact {
  padding: 4rem 0;
  background: var(--primary-light);
  border-top: 1px solid var(--border);
}

@media (min-width: 1024px) {
  .contact {
    padding: 5rem 0;
  }
}

.contact-inner {
  display: grid;
  grid-template-columns: 1fr;
  gap: 3rem;
}

@media (min-width: 1024px) {
  .contact-inner {
    grid-template-columns: 0.9fr 1.1fr;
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

.contact-title {
  margin: 0 0 1rem;
  font-size: 1.875rem;
  font-weight: 700;
  color: var(--text);
}

@media (min-width: 640px) {
  .contact-title {
    font-size: 2.25rem;
  }
}

.contact-text {
  margin: 0;
  font-size: 1.0625rem;
  line-height: 1.7;
  color: var(--text-muted);
}

.contact-list {
  list-style: none;
  margin: 2rem 0 0;
  padding: 0;
  display: grid;
  gap: 1.25rem;
}

.contact-list li {
  display: flex;
  align-items: flex-start;
  gap: 0.75rem;
}

.contact-list svg {
  width: 1.25rem;
  height: 1.25rem;
  flex-shrink: 0;
  margin-top: 0.125rem;
  color: var(--primary);
}

.contact-label {
  font-size: 0.8125rem;
  color: var(--text-muted);
}

.contact-value {
  font-size: 0.9375rem;
  font-weight: 600;
  color: var(--text);
}

.contact-form-card {
  padding: 2rem;
  background: var(--white);
  border: 1px solid var(--border);
  border-radius: 1rem;
  box-shadow: 0 20px 25px -5px rgba(0, 0, 0, 0.06);
}

.contact-form {
  display: grid;
  gap: 1.25rem;
}

.field {
  display: grid;
  gap: 0.375rem;
}

.field label {
  font-size: 0.875rem;
  font-weight: 600;
  color: var(--text);
}

.field input,
.field textarea {
  padding: 0.75rem 1rem;
  font-size: 1rem;
  font-family: inherit;
  color: var(--text);
  background: var(--white);
  border: 1px solid var(--border);
  border-radius: 0.5rem;
  resize: vertical;
}

.field input:focus,
.field textarea:focus {
  outline: 2px solid var(--primary);
  outline-offset: 1px;
}

.contact-submit {
  padding: 0.875rem 1.5rem;
  font-size: 1rem;
  font-weight: 600;
  color: var(--white);
  background: var(--primary);
  border: none;
  border-radius: 9999px;
  cursor: pointer;
  transition: background 0.2s;
}

.contact-submit:hover {
  background: var(--primary-dark);
}

.contact-success {
  text-align: center;
  padding: 1.5rem 0;
}

.contact-success svg {
  width: 2.5rem;
  height: 2.5rem;
  margin-bottom: 0.75rem;
  color: var(--primary);
}

.contact-success h3 {
  margin: 0 0 0.5rem;
  font-size: 1.25rem;
  font-weight: 700;
  color: var(--text);
}

.contact-success p {
  margin: 0;
  font-size: 0.9375rem;
  color: var(--text-muted);
}
</style>
