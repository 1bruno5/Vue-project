<template>
  <section class="section" id="help">
    <h2 class="section-title">How Can We Help?</h2>
    <p class="section-subtitle">Your satisfaction is our priority</p>
    <div class="help-grid">
      <div class="help-card">
        <div class="help-icon"></div>
        <h3>Shipping & Returns</h3>
        <p>Free shipping on orders over $100. 30-day return policy on all items.</p>
      </div>
      <div class="help-card">
        <div class="help-icon"></div>
        <h3>Customer Support</h3>
        <p>Our team is available 24/7 to assist you with any questions.</p>
      </div>
      <div class="help-card">
        <div class="help-icon"></div>
        <h3>Secure Payments</h3>
        <p>All transactions are encrypted and secured for your protection.</p>
      </div>
    </div>
  </section>
</template>

<script>
export default {
  name: 'Help'
}
</script>

<style scoped>
.help-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
  gap: 2rem;
  max-width: 900px;
  margin: 0 auto;
}

.help-card {
  background: white;
  padding: 2rem;
  border-radius: 15px;
  text-align: center;
}

.help-icon {
  font-size: 3rem;
  margin-bottom: 1rem;
}

.help-card h3 {
  font-family: Georgia, serif;
  font-size: 1.5rem;
  margin-bottom: 1rem;
  color: var(--primary);
}

.help-card p {
  color: var(--text-light);
}
</style>