<template>
  <section class="section" id="about">
    <h2 class="section-title">Our Story</h2>
    <p class="section-subtitle">Crafting excellence since 2020</p>
    <div class="about-content">
      <p>At LUXE COLLECTIVE, we believe that true luxury lies in the details. Each piece in our collection is carefully selected for its exceptional quality, timeless design, and the story it tells.</p>
      <p>Our mission is to bring you products that transcend fleeting trends, offering enduring style and uncompromising craftsmanship that you'll treasure for years to come.</p>
    </div>
  </section>
</template>

<script>
export default {
  name: 'About'
}
</script>

<style scoped>
.about-content {
  max-width: 800px;
  margin: 0 auto;
  text-align: center;
  line-height: 2;
  color: var(--text-light);
}

.about-content p {
  margin-bottom: 1.5rem;
}
</style>