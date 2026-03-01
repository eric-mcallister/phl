<script setup>
import { ref, onMounted, onUnmounted } from 'vue'

const navItems = [
  { label: 'About', id: 'about' },
  { label: 'Mission', id: 'mission' },
  { label: 'Programs', id: 'programs' },
  { label: 'Impact', id: 'impact' },
  { label: 'Stories', id: 'stories' },
  { label: 'Get Involved', id: 'get-involved' },
  { label: 'Donate', id: 'donate' },
  { label: 'Blog', id: 'blog' },
  { label: 'Contact', id: 'contact' },
]

const activeSection = ref('about')
let observer = null

function scrollToSection(id) {
  const el = document.getElementById(id)
  if (el) {
    el.scrollIntoView({ behavior: 'smooth', block: 'start' })
    activeSection.value = id
  }
}

onMounted(() => {
  const sectionIds = navItems.map((item) => item.id)
  observer = new IntersectionObserver(
    (entries) => {
      const intersecting = entries.filter((e) => e.isIntersecting)
      if (intersecting.length === 0) return
      const topmost = intersecting.sort(
        (a, b) => a.boundingClientRect().top - b.boundingClientRect().top
      )[0]
      activeSection.value = topmost.target.id
    },
    {
      rootMargin: '-20% 0px -70% 0px',
      threshold: 0,
    }
  )
  sectionIds.forEach((id) => {
    const el = document.getElementById(id)
    if (el) observer.observe(el)
  })
})

onUnmounted(() => {
  if (observer) {
    observer.disconnect()
  }
})
</script>

<template>
  <header class="header">
    <div class="header-inner container">
      <a href="#" class="logo" @click.prevent="scrollToSection('about')">
        <span class="logo-icon" aria-hidden="true">
          <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
            <path d="M12 2L4 8v6l8 8 8-8V8L12 2z" stroke-linecap="round" stroke-linejoin="round"/>
            <path d="M12 8v8M8 12h8" stroke-linecap="round"/>
          </svg>
        </span>
        <span class="logo-text">Pampers Hugs & Luvs</span>
      </a>
      <nav class="nav">
        <a
          v-for="item in navItems"
          :key="item.id"
          href="#"
          class="nav-link"
          :class="{ 'nav-link--active': activeSection === item.id }"
          @click.prevent="scrollToSection(item.id)"
        >
          {{ item.label }}
        </a>
      </nav>
      <div class="header-actions">
        <button type="button" class="icon-btn" aria-label="Contact" @click="scrollToSection('contact')">
          <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" width="20" height="20">
            <path d="M22 16.92v3a2 2 0 01-2.18 2 19.79 19.79 0 01-8.63-3.07 19.5 19.5 0 01-6-6 19.79 19.79 0 013.07-8.67A2 2 0 0119.4 4h3a2 2 0 012 2.18 19.79 19.79 0 01-3.07 8.67 19.5 19.5 0 01-6 6 19.79 19.79 0 01-8.63 3.07" stroke-linecap="round" stroke-linejoin="round"/>
          </svg>
        </button>
        <button type="button" class="btn-donate" @click="scrollToSection('donate')">
          Donate Now
        </button>
      </div>
    </div>
  </header>
</template>

<style scoped>
.header {
  position: sticky;
  top: 0;
  z-index: 100;
  background: var(--white);
  border-bottom: 1px solid var(--border);
}

.header-inner {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 1rem;
  padding: 0.75rem 1.5rem;
  min-height: 64px;
}

.logo {
  display: flex;
  align-items: center;
  gap: 0.5rem;
  text-decoration: none;
  color: var(--text);
  font-weight: 700;
  font-size: 1.25rem;
}

.logo-icon {
  display: flex;
  align-items: center;
  justify-content: center;
  width: 32px;
  height: 32px;
  color: var(--primary);
}

.logo-icon svg {
  width: 24px;
  height: 24px;
}

.nav {
  display: none;
  align-items: center;
  gap: 0.25rem;
}

@media (min-width: 1024px) {
  .nav {
    display: flex;
  }
}

.nav-link {
  padding: 0.5rem 0.75rem;
  text-decoration: none;
  color: var(--text-muted);
  font-size: 0.9rem;
  font-weight: 500;
  border-radius: 4px;
  transition: color 0.2s;
}

.nav-link:hover {
  color: var(--primary);
}

.nav-link--active {
  color: var(--primary);
  border-bottom: 2px solid var(--primary);
  border-radius: 0;
}

.header-actions {
  display: flex;
  align-items: center;
  gap: 0.75rem;
}

.icon-btn {
  display: flex;
  align-items: center;
  justify-content: center;
  width: 40px;
  height: 40px;
  padding: 0;
  border: none;
  background: transparent;
  color: var(--text-muted);
  cursor: pointer;
  border-radius: 8px;
  transition: color 0.2s, background 0.2s;
}

.icon-btn:hover {
  color: var(--primary);
  background: var(--primary-light);
}

.btn-donate {
  padding: 0.5rem 1.25rem;
  background: var(--primary);
  color: var(--white);
  font-weight: 600;
  font-size: 0.9rem;
  border: none;
  border-radius: 8px;
  cursor: pointer;
  transition: background 0.2s, transform 0.1s;
}

.btn-donate:hover {
  background: var(--primary-dark);
}
</style>
