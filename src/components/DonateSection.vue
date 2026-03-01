<script setup>
defineOptions({
  name: 'DonateSection',
})
</script>

<template>
  <section id="donate" class="donate">
    <div class="donate-bg" aria-hidden="true" />
    <div class="container donate-inner">
      <h2 class="donate-title">Every Dollar Makes a Difference</h2>
      <p class="donate-desc">
        Your generosity directly funds life-changing programs in communities that need it most.
      </p>
      <div class="donate-impact">
        <span><strong>$25</strong> = School supplies for a child</span>
        <span><strong>$50</strong> = Clean water for a family</span>
        <span><strong>$100</strong> = Medical care for a village</span>
      </div>
      <div class="donate-amounts">
        <button type="button" class="amount-btn">$25</button>
        <button type="button" class="amount-btn">$50</button>
        <button type="button" class="amount-btn amount-btn--active">$100</button>
        <button type="button" class="amount-btn">$250</button>
        <button type="button" class="amount-btn">Custom</button>
      </div>
      <button type="button" class="btn-donate-cta">
        Donate Now
        <svg class="btn-icon" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
          <path d="M4.318 6.318a4.5 4.5 0 000 6.364L12 20.364l7.682-7.682a4.5 4.5 0 00-6.364-6.364L12 7.636l-1.318-1.318a4.5 4.5 0 00-6.364 0z" stroke-linecap="round" stroke-linejoin="round"/>
        </svg>
      </button>
      <div class="donate-trust">
        <span>100% Tax Deductible</span>
        <span>Charity Navigator 4-Star</span>
      </div>
    </div>
  </section>
</template>

<style scoped>
.donate {
  position: relative;
  overflow: hidden;
  padding: 4rem 0;
  background: linear-gradient(135deg, var(--primary) 0%, var(--primary-dark) 100%);
}

.donate-bg {
  position: absolute;
  inset: 0;
  pointer-events: none;
  background: radial-gradient(circle at 50% 50%, rgba(255,255,255,0.1) 0%, transparent 50%);
}

.donate-inner {
  position: relative;
  max-width: 48rem;
  margin-left: auto;
  margin-right: auto;
  text-align: center;
}

.donate-title {
  margin: 0 0 1rem;
  font-size: 1.875rem;
  font-weight: 700;
  color: var(--white);
}

@media (min-width: 640px) {
  .donate-title {
    font-size: 2.25rem;
  }
}

.donate-desc {
  margin: 0;
  font-size: 1.125rem;
  color: rgba(255, 255, 255, 0.9);
}

.donate-impact {
  display: flex;
  flex-wrap: wrap;
  align-items: center;
  justify-content: center;
  gap: 1.5rem;
  margin-top: 2rem;
  font-size: 0.875rem;
  color: rgba(255, 255, 255, 0.9);
}

.donate-impact strong {
  color: var(--white);
}

.donate-amounts {
  display: flex;
  flex-wrap: wrap;
  align-items: center;
  justify-content: center;
  gap: 0.75rem;
  margin-top: 2.5rem;
}

.amount-btn {
  padding: 0.75rem 1.5rem;
  font-size: 1rem;
  font-weight: 600;
  border: none;
  border-radius: 9999px;
  cursor: pointer;
  background: rgba(255, 255, 255, 0.15);
  color: var(--white);
  transition: background 0.2s;
}

.amount-btn:hover {
  background: rgba(255, 255, 255, 0.25);
}

.amount-btn--active {
  background: var(--white);
  color: var(--primary-dark);
}

.btn-donate-cta {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  gap: 0.5rem;
  margin-top: 2rem;
  padding: 1rem 2.5rem;
  font-size: 1.125rem;
  font-weight: 700;
  border: none;
  border-radius: 9999px;
  cursor: pointer;
  background: var(--white);
  color: var(--primary-dark);
  box-shadow: 0 10px 15px -3px rgba(0, 0, 0, 0.2);
  transition: transform 0.1s, box-shadow 0.2s;
}

.btn-donate-cta:hover {
  box-shadow: 0 20px 25px -5px rgba(0, 0, 0, 0.25);
}

.btn-icon {
  width: 1.25rem;
  height: 1.25rem;
}

.donate-trust {
  display: flex;
  flex-wrap: wrap;
  align-items: center;
  justify-content: center;
  gap: 2rem;
  margin-top: 2.5rem;
  font-size: 0.875rem;
  color: rgba(255, 255, 255, 0.8);
}
</style>
