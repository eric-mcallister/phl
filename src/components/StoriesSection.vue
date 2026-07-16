<script setup>
</script>

<template>
  <section id="stories" class="stories">
    <div class="container stories-inner">
      <span class="eyebrow">Stories</span>
      <h2 class="stories-title">Behind every number is a family</h2>

      <blockquote class="quote-card">
        <svg class="quote-mark" viewBox="0 0 24 24" fill="currentColor">
          <path d="M9.983 3v7.391c0 5.704-3.731 9.57-8.983 10.609l-.995-2.151c2.432-.917 3.995-3.005 3.995-5.849h-4v-10h9.983zm14.017 0v7.391c0 5.704-3.748 9.57-9 10.609l-.996-2.151c2.433-.917 3.996-3.005 3.996-5.849h-3.983v-10h9.983z" />
        </svg>
        <p class="quote-text">
          Before this program, we didn't know where our next meal was coming from. Now my daughter has clothes that
          fit, food on the table, and a chance to go to school.
        </p>
        <footer class="quote-author">— A mother from one of our partner communities</footer>
      </blockquote>

      <p class="stories-footer">
        Every number in our impact report represents a real family. Read more stories from the people whose lives
        have been changed by this community's generosity.
      </p>
    </div>
  </section>
</template>

<style scoped>
.stories {
  padding: 4rem 0;
  background: var(--primary-light);
  border-top: 1px solid var(--border);
}

@media (min-width: 1024px) {
  .stories {
    padding: 5rem 0;
  }
}

.stories-inner {
  max-width: 44rem;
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

.stories-title {
  margin: 0 0 2.5rem;
  font-size: 1.875rem;
  font-weight: 700;
  color: var(--text);
}

@media (min-width: 640px) {
  .stories-title {
    font-size: 2.25rem;
  }
}

.quote-card {
  margin: 0;
  padding: 2.5rem 2rem;
  background: var(--white);
  border: 1px solid var(--border);
  border-radius: 1rem;
  box-shadow: 0 20px 25px -5px rgba(0, 0, 0, 0.06);
}

.quote-mark {
  width: 2rem;
  height: 2rem;
  color: var(--primary);
  opacity: 0.5;
}

.quote-text {
  margin: 1rem 0 1.25rem;
  font-size: 1.25rem;
  line-height: 1.6;
  font-style: italic;
  color: var(--text);
}

.quote-author {
  font-size: 0.9375rem;
  font-weight: 600;
  color: var(--text-muted);
}

.stories-footer {
  margin: 2rem 0 0;
  font-size: 1rem;
  line-height: 1.6;
  color: var(--text-muted);
}
</style>
