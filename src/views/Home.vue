<template>
  <div>
    <!-- Hero Section -->
    <section class="hero">
      <div class="hero-content">
        <div class="hero-text">
          <h1>
            Elegance
            <strong>Redefined</strong>
          </h1>
          <p>Discover our curated collection of timeless pieces that blend contemporary design with classic sophistication. Each item tells a story of craftsmanship and style.</p>
          <button class="btn-primary" @click="scrollToProducts">Featured collection</button>
        </div>
        <div class="hero-image">
          <svg width="100%" height="500" viewBox="0 0 500 500">
            <defs>
              <linearGradient id="heroGrad" x1="0%" y1="0%" x2="100%" y2="100%">
                <stop offset="0%" style="stop-color:#8B6F47;stop-opacity:1" />
                <stop offset="100%" style="stop-color:#D4AF37;stop-opacity:1" />
              </linearGradient>
            </defs>
            <rect x="50" y="50" width="400" height="400" rx="20" fill="url(#heroGrad)" opacity="0.2"/>
            <circle cx="250" cy="180" r="80" fill="#2C1810" opacity="0.1"/>
            <rect x="150" y="280" width="200" height="150" rx="10" fill="#8B6F47" opacity="0.3"/>
            <text x="250" y="250" font-family="Georgia, serif" font-size="120" font-weight="700" fill="#2C1810" opacity="0.1" text-anchor="middle">L</text>
          </svg>
        </div>
      </div>
    </section>

    <!-- Products Section -->
    <section class="section">
      <h2 class="section-title"></h2>
      <p class="section-subtitle">Handpicked essentials for the discerning individual</p>
      
      <div class="product-grid">
        <div v-for="product in products" :key="product.id" class="product-card">
          <div class="product-image">{{ product.emoji }}</div>
          <div class="product-info">
            <div class="product-category">{{ product.category }}</div>
            <h3 class="product-name">{{ product.name }}</h3>
            <p class="product-description">{{ product.description }}</p>
            <div class="product-footer">
              <div class="product-price">account</div>

            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- Product Showcase -->
    <section class="showcase-section">
      <h2 class="section-title">Featured collection</h2>
      <p class="section-subtitle">Premium products curated for excellence</p>
      
      <div class="showcase-grid">
        <div v-for="item in showcaseItems" :key="item.id" class="showcase-card">
          <div class="showcase-image">
            <img :src="item.image" :alt="item.name">
          </div>
          <div class="showcase-info">
            <h3 class="showcase-name">{{ item.name }}</h3>
            <p class="showcase-desc">{{ item.description }}</p>
          </div>
        </div>
      </div>
    </section>

    <!-- Explore More -->
    <section class="explore-section">
      <div class="explore-content">
        <h2 class="explore-title">Explore More</h2>
        <p class="explore-text">Discover the latest collections and timeless pieces that define luxury</p>
        <button class="explore-btn" @click="scrollToProducts">Explore Collection</button>
      </div>
    </section>
  </div>
</template>

<script>
export default {
  name: 'Home',
  data() {
    return {
      products: [

      ],
      showcaseItems: [
        { id: 1, name: "Premium Laptops", description: "High-performance computing for professionals and creatives", image: "/lap.jpg" },
        { id: 2, name: "Luxury Watches", description: "Swiss craftsmanship meets timeless elegance", image: "/watch.jpg" },
        { id: 3, name: "Designer Bags", description: "Handcrafted leather accessories for the sophisticated", image: "/bag.jpg" },
        { id: 4, name: "Laptop Accessories", description: "Premium stands and cooling solutions", image: "/cooler.jpg" }
      ]
    }
  },
  methods: {
    scrollToProducts() {
      const productsSection = document.querySelector('.product-grid')
      if (productsSection) {
        productsSection.scrollIntoView({ behavior: 'smooth', block: 'start' })
      }
    }
  }
}
</script>

<style scoped>
.hero {
  min-height: 70vh;
  background: linear-gradient(135deg, #F8F5F0 0%, #E8DCC8 100%);
  display: flex;
  align-items: center;
  justify-content: center;
  padding: 4rem 5%;
  position: relative;
  overflow: hidden;
}

.hero::before {
  content: '';
  position: absolute;
  top: -50%;
  right: -20%;
  width: 80%;
  height: 150%;
  background: radial-gradient(circle, rgba(212, 175, 55, 0.1) 0%, transparent 70%);
  animation: float 20s ease-in-out infinite;
}

@keyframes float {
  0%, 100% { transform: translate(0, 0) rotate(0deg); }
  50% { transform: translate(-30px, 30px) rotate(5deg); }
}

.hero-content {
  max-width: 1400px;
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 4rem;
  align-items: center;
  position: relative;
  z-index: 1;
}

.hero-text h1 {
  font-family: Georgia, serif;
  font-size: 4.5rem;
  font-weight: 300;
  color: var(--primary);
  line-height: 1.1;
  margin-bottom: 1.5rem;
  animation: fadeInUp 1s ease;
}

.hero-text h1 strong {
  font-weight: 700;
  display: block;
  color: var(--secondary);
}

.hero-text p {
  font-size: 1.1rem;
  color: var(--text-light);
  margin-bottom: 2.5rem;
  animation: fadeInUp 1s ease 0.2s both;
}

.btn-primary {
  background: var(--primary);
  color: white;
  border: 2px solid var(--primary);
  padding: 1rem 3rem;
  font-size: 1rem;
  font-weight: 600;
  letter-spacing: 2px;
  cursor: pointer;
  transition: all 0.4s ease;
  border-radius: 50px;
  text-transform: uppercase;
  font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', sans-serif;
}

.btn-primary:hover {
  background: transparent;
  color: var(--primary);
  transform: translateY(-3px);
  box-shadow: 0 10px 30px rgba(44, 24, 16, 0.2);
}

.hero-text .btn-primary {
  animation: fadeInUp 1s ease 0.4s both;
}

.hero-image {
  position: relative;
  animation: fadeIn 1.2s ease 0.3s both;
}

.hero-image svg {
  width: 100%;
  border-radius: 20px;
}

@keyframes fadeInUp {
  from {
    opacity: 0;
    transform: translateY(30px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

@keyframes fadeIn {
  from { opacity: 0; }
  to { opacity: 1; }
}

.product-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
  gap: 3rem;
}

.product-card {
  background: white;
  border-radius: 15px;
  overflow: hidden;
  box-shadow: 0 10px 30px rgba(44, 24, 16, 0.08);
  transition: all 0.4s ease;
}

.product-card:hover {
  transform: translateY(-10px);
}

.product-image {
  width: 100%;
  height: 350px;
  background: linear-gradient(135deg, #F0EBE3, #E8DCC8);
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 5rem;
}

.product-info {
  padding: 1.5rem;
}

.product-category {
  color: var(--secondary);
  font-size: 0.85rem;
  font-weight: 600;
  text-transform: uppercase;
  margin-bottom: 0.5rem;
}

.product-name {
  font-family: Georgia, serif;
  font-size: 1.5rem;
  margin-bottom: 0.5rem;
  color: var(--primary);
}

.product-description {
  color: var(--text-light);
  font-size: 0.9rem;
  margin-bottom: 1rem;
}

.product-footer {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-top: 1.5rem;
}

.product-price {
  font-size: 1.5rem;
  font-weight: 700;
  color: var(--primary);
}

.add-to-cart {
  background: var(--primary);
  color: white;
  border: none;
  padding: 0.7rem 1.5rem;
  border-radius: 50px;
  cursor: pointer;
  font-weight: 600;
}

.showcase-section {
  padding: 6rem 5%;
  max-width: 1400px;
  margin: 0 auto;
  background: white;
}

.showcase-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
  gap: 2.5rem;
  margin-top: 3rem;
}

.showcase-card {
  background: var(--bg-light);
  border-radius: 20px;
  overflow: hidden;
  box-shadow: 0 5px 20px rgba(44, 24, 16, 0.08);
  transition: all 0.4s ease;
}

.showcase-card:hover {
  transform: translateY(-15px);
}

.showcase-image {
  width: 100%;
  height: 300px;
  overflow: hidden;
  background: linear-gradient(135deg, #E8DCC8, #F0EBE3);
}

.showcase-image img {
  width: 100%;
  height: 100%;
  object-fit: cover;
  transition: transform 0.4s ease;
}

.showcase-card:hover .showcase-image img {
  transform: scale(1.1);
}

.showcase-info {
  padding: 2rem;
  text-align: center;
}

.showcase-name {
  font-family: Georgia, serif;
  font-size: 1.6rem;
  color: var(--primary);
  margin-bottom: 0.8rem;
}

.showcase-desc {
  color: var(--text-light);
  font-size: 1rem;
}

.explore-section {
  min-height: 60vh;
  background: linear-gradient(rgba(44, 24, 16, 0.7), rgba(44, 24, 16, 0.7)), 
              linear-gradient(135deg, #8B6F47, #D4AF37);
  display: flex;
  align-items: center;
  justify-content: center;
  padding: 4rem 5%;
  margin: 6rem 0;
}

.explore-content {
  text-align: center;
  color: white;
  max-width: 800px;
}

.explore-title {
  font-family: Georgia, serif;
  font-size: 4rem;
  font-weight: 700;
  margin-bottom: 1.5rem;
  text-shadow: 2px 2px 10px rgba(0, 0, 0, 0.5);
}

.explore-text {
  font-size: 1.3rem;
  margin-bottom: 2.5rem;
  text-shadow: 1px 1px 5px rgba(0, 0, 0, 0.5);
}

.explore-btn {
  background: var(--accent);
  color: var(--primary);
  border: 2px solid var(--accent);
  padding: 1.2rem 3.5rem;
  font-size: 1.1rem;
  font-weight: 700;
  cursor: pointer;
  border-radius: 50px;
  text-transform: uppercase;
}

.explore-btn:hover {
  background: transparent;
  color: white;
  border-color: white;
}

@media (max-width: 968px) {
  .hero-content {
    grid-template-columns: 1fr;
    gap: 2rem;
  }

  .hero-text h1 {
    font-size: 3rem;
  }
  
  .hero-image {
    order: -1;
  }
  
  .product-grid,
  .showcase-grid {
    grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
  }
}

@media (max-width: 640px) {
  .hero-text h1 {
    font-size: 2.5rem;
  }
}
</style>