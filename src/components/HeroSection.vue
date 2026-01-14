<template>
  <section class="hero">
    <!-- Background Video -->
    <video 
      class="hero-video" 
      autoplay 
      muted 
      loop 
      playsinline
    >
      <source src="https://framerusercontent.com/assets/DR78Icz55UYL0sGqUIsh6DrAXag.mp4" type="video/mp4">
      Your browser does not support the video tag.
    </video>
    
    <!-- Video Overlay -->
    <div class="hero-overlay"></div>
    
    <!-- Hero Content -->
    <div class="hero-content">
      <h1 class="hero-title">Amplify Your Brand's Influence</h1>
    </div>

    <!-- Footer positioned over video -->
    <footer class="hero-footer">
      <div class="footer-content">
        <div class="footer-left">
          <p class="copyright">©LANG HOLDINGS. All Rights Reserved</p>
        </div>
        <div class="footer-right">
          <a href="#" class="footer-link" @click.prevent="$emit('navigate', 'cookie-policy')">Cookie Policy</a>
          <a href="#" class="footer-link" @click.prevent="$emit('navigate', 'privacy-policy')">Privacy Policy</a>
          <a href="#" class="footer-link" @click.prevent="$emit('navigate', 'related-links')">Related Links</a>
        </div>
      </div>
    </footer>
  </section>
</template>

<script>
export default {
  name: 'HeroSection',
  emits: ['navigate']
}
</script>

<style scoped>
.hero {
  height: 100vh;
  display: flex;
  align-items: center;
  justify-content: center;
  background-color: #000;
  color: #fff;
  text-align: center;
  position: relative;
  overflow: hidden;
}

.hero-video {
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  object-fit: cover;
  z-index: 1;
}

.hero-overlay {
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  background-color: rgba(0, 0, 0, 0.4);
  z-index: 2;
}

.hero-content {
  max-width: 1200px;
  padding: 0 20px;
  position: relative;
  z-index: 3;
}

.hero-title {
  font-family: 'Times New Roman', serif;
  font-size: 4rem;
  font-weight: bold;
  letter-spacing: 2px;
  margin: 0;
  opacity: 0;
  animation: fadeInUp 2s ease-out 0.5s forwards;
  line-height: 1.2;
  text-shadow: 2px 2px 4px rgba(0, 0, 0, 0.8);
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

/* Responsive design */
@media (max-width: 768px) {
  .hero-title {
    font-size: 2.5rem;
    letter-spacing: 1px;
  }
}

@media (max-width: 480px) {
  .hero-title {
    font-size: 2rem;
  }
}

/* Footer on video */
.hero-footer {
  position: absolute;
  bottom: 0;
  left: 0;
  right: 0;
  background-color: transparent;
  padding: 20px 0;
  z-index: 10;
}

.hero-footer .footer-content {
  max-width: 1200px;
  margin: 0 auto;
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 0 20px;
}

.hero-footer .footer-left {
  flex: 1;
  text-align: left;
}

.hero-footer .copyright {
  color: #fff;
  font-family: 'Times New Roman', serif;
  font-size: 14px;
  margin: 0;
  letter-spacing: 0.5px;
  text-align: left;
}

.hero-footer .footer-right {
  display: flex;
  gap: 30px;
  align-items: center;
}

.hero-footer .footer-link {
  color: #fff;
  text-decoration: none;
  font-family: 'Orbitron', monospace;
  font-size: 12px;
  font-weight: 400;
  letter-spacing: 0.5px;
  transition: color 0.3s ease;
  text-transform: capitalize;
}

.hero-footer .footer-link:hover {
  color: #FFD700;
}

@media (max-width: 768px) {
  .hero-footer .footer-content {
    flex-direction: column;
    gap: 15px;
    text-align: center;
  }
  
  .hero-footer .footer-right {
    gap: 20px;
  }
  
  .hero-footer .footer-link {
    font-size: 11px;
  }
}
</style>
