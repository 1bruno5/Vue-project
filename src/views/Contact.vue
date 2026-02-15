<template>
  <section class="section" id="contact">
    <h2 class="section-title">Get In Touch</h2>
    <p class="section-subtitle">We'd love to hear from you</p>
    
    <div class="contact-container">
      <div class="contact-cards">
        <div class="contact-card">
          <div class="contact-icon"></div>
          <h3>Email Us</h3>
          <p>hello@luxecollective.com</p>
        </div>
        <div class="contact-card">
          <div class="contact-icon"></div>
          <h3>Call Us</h3>
          <p>+1 (555) 123-4567</p>
        </div>
        <div class="contact-card">
          <div class="contact-icon"></div>
          <h3>Visit Us</h3>
          <p>123 Fashion Ave, NY 10001</p>
        </div>
      </div>
      
      <div class="contact-form-wrapper">
        <h3>Send Us a Message</h3>
        <form @submit.prevent="submitForm">
          <div class="form-group">
            <label>Your Name</label>
            <input v-model="form.name" type="text" placeholder="John Doe" required>
          </div>
          <div class="form-group">
            <label>Email Address</label>
            <input v-model="form.email" type="email" placeholder="john@example.com" required>
          </div>
          <div class="form-group">
            <label>Message</label>
            <textarea v-model="form.message" placeholder="How can we help you?" rows="5" required></textarea>
          </div>
          <button type="submit" class="btn-primary full-width">Send Message</button>
        </form>
      </div>
    </div>
  </section>
</template>

<script>
export default {
  name: 'Contact',
  data() {
    return {
      form: {
        name: '',
        email: '',
        message: ''
      }
    }
  },
  methods: {
    submitForm() {
      alert('Thank you for your message! We will get back to you soon.')
      this.form = { name: '', email: '', message: '' }
    }
  }
}
</script>

<style scoped>
.contact-container {
  max-width: 900px;
  margin: 0 auto;
}

.contact-cards {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
  gap: 2rem;
  margin-bottom: 3rem;
}

.contact-card {
  background: white;
  padding: 2rem;
  border-radius: 15px;
  text-align: center;
  box-shadow: 0 10px 30px rgba(44, 24, 16, 0.08);
}

.contact-icon {
  font-size: 3rem;
  margin-bottom: 1rem;
}

.contact-card h3 {
  font-family: Georgia, serif;
  font-size: 1.3rem;
  margin-bottom: 0.5rem;
  color: var(--primary);
}

.contact-card p {
  color: var(--text-light);
}

.contact-form-wrapper {
  background: white;
  padding: 3rem;
  border-radius: 20px;
  box-shadow: 0 10px 30px rgba(44, 24, 16, 0.08);
}

.contact-form-wrapper h3 {
  font-family: Georgia, serif;
  font-size: 1.8rem;
  margin-bottom: 2rem;
  text-align: center;
  color: var(--primary);
}

.full-width {
  width: 100%;
}

textarea {
  resize: vertical;
  min-height: 100px;
}
</style>