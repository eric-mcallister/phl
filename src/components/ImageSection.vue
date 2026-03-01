<template>
  <section class="image-section">
    <div class="container">
      <div class="image-wrapper">
        <img
          src="https://images.unsplash.com/photo-1488521787991-ed7bbaae773c?w=1200&h=600&fit=crop&q=80"
          alt="Children in a community program smiling and learning together"
          loading="eager"
          class="image"
        />
      </div>
    </div>
  </section>
</template>

<style scoped>
.image-section {
  padding: 2rem 0 4rem;
}

@media (min-width: 1024px) {
  .image-section {
    padding: 3rem 0 5rem;
  }
}

.image-wrapper {
  max-width: 80rem;
  margin: 0 auto;
  overflow: hidden;
  border-radius: 1rem;
  box-shadow: 0 25px 50px -12px rgba(0, 0, 0, 0.15);
  border: 1px solid var(--border);
}

.image {
  width: 100%;
  height: auto;
  display: block;
  vertical-align: middle;
}
</style>
