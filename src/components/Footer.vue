<template>
  <footer class="footer">
    <div class="footer-content">
      <!-- Left side - Copyright -->
      <div class="footer-left">
        <p class="copyright">©LANG HOLDINGS. All Rights Reserved</p>
      </div>
      
      <!-- Right side - Policy Links -->
      <div class="footer-right">
        <a href="#" class="footer-link" @click.prevent="navigateTo('cookie-policy')">Cookie Policy</a>
        <a href="#" class="footer-link" @click.prevent="navigateTo('privacy-policy')">Privacy Policy</a>
        <a href="#" class="footer-link" @click.prevent="navigateTo('related-links')">Related Links</a>
      </div>
    </div>
  </footer>
</template>

<script>
export default {
  name: 'Footer',
  emits: ['navigate'],
  methods: {
    navigateTo(page) {
      this.$emit('navigate', page)
    }
  }
}
</script>

<style scoped>
.footer {
  background-color: transparent;
  border-top: none;
  padding: 20px 0;
  margin-top: auto;
  position: relative;
  z-index: 10;
}

.footer-content {
  max-width: 1200px;
  margin: 0 auto;
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 0 20px;
}

.footer-left {
  flex: 1;
}

.copyright {
  color: #fff;
  font-family: 'Times New Roman', serif;
  font-size: 14px;
  margin: 0;
  letter-spacing: 0.5px;
}

.footer-right {
  display: flex;
  gap: 30px;
  align-items: center;
}

.footer-link {
  color: #fff;
  text-decoration: none;
  font-family: 'Orbitron', monospace;
  font-size: 12px;
  font-weight: 400;
  letter-spacing: 0.5px;
  transition: color 0.3s ease;
  text-transform: capitalize;
}

.footer-link:hover {
  color: #FFD700;
}

/* Mobile responsiveness */
@media (max-width: 768px) {
  .footer-content {
    flex-direction: column;
    gap: 15px;
    text-align: center;
  }
  
  .footer-right {
    gap: 20px;
  }
  
  .footer-link {
    font-size: 11px;
  }
}
</style>

