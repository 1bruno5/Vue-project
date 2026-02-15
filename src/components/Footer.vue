<template>
  <footer class="footer">
    <div class="footer-content">
      <div class="footer-section">
        <h3>LUXE COLLECTIVE</h3>
        <p>Elevating everyday luxury through exceptional design and uncompromising quality.</p>
      </div>
      <div class="footer-section">
        <h3>Quick Links</h3>
        <router-link to="/">Home</router-link>
        <router-link to="/about">About Us</router-link>
        <router-link to="/help">Help Center</router-link>
        <router-link to="/contact">Contact</router-link>
      </div>
      <div class="footer-section">
        <h3>Customer Care</h3>
        <a href="#">Shipping Information</a>
        <a href="#">Returns & Exchanges</a>
        <a href="#">Size Guide</a>
        <a href="#">FAQ</a>
      </div>
    </div>
    <div class="copyright">
      <p>© 2026 LUXE COLLECTIVE. All rights reserved. Crafted with excellence.</p>
    </div>
  </footer>
</template>

<script>
export default {
  name: 'Footer'
}
</script>

<style scoped>
.footer {
  background: #1A1410;
  color: #C4B5A0;
  padding: 4rem 5%;
  margin-top: 6rem;
}

.footer-content {
  max-width: 1400px;
  margin: 0 auto;
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
  gap: 3rem;
}

.footer-section h3 {
  font-family: Georgia, serif;
  font-size: 1.5rem;
  margin-bottom: 1.5rem;
  color: #D4AF37;
}

.footer-section p {
  line-height: 1.8;
  margin-bottom: 1rem;
}

.footer-section a {
  color: #C4B5A0;
  text-decoration: none;
  display: block;
  margin-bottom: 0.5rem;
  transition: color 0.3s ease;
}

.footer-section a:hover {
  color: #D4AF37;
}

.copyright {
  text-align: center;
  margin-top: 3rem;
  padding-top: 2rem;
  border-top: 1px solid rgba(196, 181, 160, 0.2);
  color: #8B7B6A;
}
</style>