<template>
  <div id="app">
    <Navigation :cartCount="cartItemCount" @toggle-cart="toggleCart" />
    
    <router-view @add-to-cart="addToCart" />
    
    <Footer />
  </div>
</template>

<script>
import Navigation from './components/Navigation.vue'
import Footer from './components/Footer.vue'

export default {
  name: 'App',
  components: {
    Navigation,
    Footer
  },
  data() {
    return {
      cart: [],
      isCartOpen: false
    }
  },
  computed: {
    cartItemCount() {
      return this.cart.reduce((sum, item) => sum + item.quantity, 0)
    }
  },
  methods: {
    addToCart(product) {
      const existingItem = this.cart.find(item => item.id === product.id)
      if (existingItem) {
        existingItem.quantity++
      } else {
        this.cart.push({ ...product, quantity: 1 })
      }
      alert('Added to cart! 🛍️')
    },
    toggleCart() {
      this.isCartOpen = !this.isCartOpen
    }
  }
}
</script>

<style>
@import './style.css';
</style>