<script setup>
const posts = [
  {
    tag: 'Field Notes',
    date: 'June 2026',
    title: 'A New Well, A New Beginning in Kariti Village',
    excerpt:
      'After eight months of planning and digging, Kariti village celebrated its first clean water well — cutting a two-hour daily walk down to zero.',
  },
  {
    tag: 'Program Update',
    date: 'May 2026',
    title: 'Early Learning Program Expands to Three New Communities',
    excerpt:
      'Thanks to your support, 200 more children now have access to pre-school readiness classes before starting primary school.',
  },
  {
    tag: 'Volunteer Spotlight',
    date: 'April 2026',
    title: 'Meet Sofia: Five Years of Saturday Mornings Well Spent',
    excerpt:
      'What started as a single essentials drive turned into half a decade of mentorship. Here is what keeps her coming back.',
  },
]
</script>

<template>
  <section id="blog" class="blog">
    <div class="container">
      <div class="section-head">
        <span class="eyebrow">From the Blog</span>
        <h2 class="section-title">Stories from the field</h2>
        <p class="section-desc">
          Stay up to date with stories from the field, program updates, and ways to get involved. Check back
          regularly for new posts from our team and the communities we serve.
        </p>
      </div>
      <div class="posts-grid">
        <article v-for="post in posts" :key="post.title" class="post-card">
          <div class="post-thumb" aria-hidden="true" />
          <div class="post-body">
            <div class="post-meta">
              <span class="post-tag">{{ post.tag }}</span>
              <span class="post-date">{{ post.date }}</span>
            </div>
            <h3 class="post-title">{{ post.title }}</h3>
            <p class="post-excerpt">{{ post.excerpt }}</p>
            <span class="post-link">
              Read more
              <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
                <path d="M17 8l4 4m0 0l-4 4m4-4H3" stroke-linecap="round" stroke-linejoin="round" />
              </svg>
            </span>
          </div>
        </article>
      </div>
    </div>
  </section>
</template>

<style scoped>
.blog {
  padding: 4rem 0;
  background: var(--white);
  border-top: 1px solid var(--border);
}

@media (min-width: 1024px) {
  .blog {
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

.posts-grid {
  display: grid;
  grid-template-columns: 1fr;
  gap: 1.75rem;
}

@media (min-width: 768px) {
  .posts-grid {
    grid-template-columns: repeat(3, 1fr);
  }
}

.post-card {
  overflow: hidden;
  background: var(--white);
  border: 1px solid var(--border);
  border-radius: 1rem;
  transition: transform 0.15s, box-shadow 0.15s;
}

.post-card:hover {
  transform: translateY(-2px);
  box-shadow: 0 20px 25px -5px rgba(0, 0, 0, 0.08);
}

.post-thumb {
  height: 10rem;
  background: linear-gradient(135deg, var(--primary-light) 0%, var(--primary) 130%);
}

.post-body {
  padding: 1.5rem;
}

.post-meta {
  display: flex;
  align-items: center;
  gap: 0.625rem;
  margin-bottom: 0.75rem;
  font-size: 0.8125rem;
  color: var(--text-muted);
}

.post-tag {
  padding: 0.125rem 0.625rem;
  font-weight: 600;
  color: var(--primary-dark);
  background: var(--primary-light);
  border-radius: 9999px;
}

.post-title {
  margin: 0 0 0.5rem;
  font-size: 1.0625rem;
  font-weight: 700;
  line-height: 1.4;
  color: var(--text);
}

.post-excerpt {
  margin: 0 0 1rem;
  font-size: 0.9375rem;
  line-height: 1.6;
  color: var(--text-muted);
}

.post-link {
  display: inline-flex;
  align-items: center;
  gap: 0.375rem;
  font-size: 0.9375rem;
  font-weight: 600;
  color: var(--primary);
}

.post-link svg {
  width: 1rem;
  height: 1rem;
}
</style>
