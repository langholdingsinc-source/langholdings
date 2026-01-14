<template>
  <div class="company-info">
    <!-- Hero Header -->
    <section class="hero-header">
      <div class="hero-content">
        <h1 class="hero-title">We Believe in Creation</h1>
        <div class="hero-divider"></div>
      </div>
    </section>

    <!-- Who We Are -->
    <section class="who-we-are">
      <div class="container">
        <div class="content-wrapper">
          <div class="image-section">
            <div class="image-placeholder">
              <img src="/46e19376-e841-4964-8e09-b6253fa8f88c.png" alt="Lang HQ" class="hq-image" />
            </div>
          </div>
          <div class="text-section">
            <h2 class="section-title">Who We Are</h2>
            <p class="section-text">
              Lang Holdings stands at the intersection of creativity and capital, 
              pioneering a new paradigm where artistic vision meets strategic investment. 
              We believe that true innovation emerges from the fusion of creative expression 
              and financial acumen, creating sustainable value that transcends traditional boundaries.
            </p>
            <p class="section-text">
              Our mission is to empower creators, artists, and visionaries by providing 
              the capital, resources, and strategic guidance needed to transform bold ideas 
              into lasting cultural and economic impact. We are the bridge between creative 
              ambition and market success.
            </p>
          </div>
        </div>
      </div>
    </section>

    <!-- Leadership Carousel -->
    <section class="leadership">
      <div class="leadership-header">
        <h2 class="section-title">Leadership</h2>
      </div>
      <LeadershipCarousel />
    </section>

    <!-- Corporate Identity (CI) -->
    <section class="corporate-identity">
      <div class="container">
        <h2 class="section-title">CI</h2>
        
        <!-- CI Introduction -->
        <div class="ci-intro">
          <p class="ci-intro-text">
            The LANG HOLDINGS CI embodies our commitment to creation and capital. 
            The horizontal lines symbolize the seamless integration of artistic vision and strategic investment, 
            moving towards a future of unlimited potential, expressed with simplicity and elegance.
          </p>
        </div>

        <!-- White Divider -->
        <hr class="ci-divider">

        <!-- CI Details Section -->
        <div class="ci-details">
          <div class="ci-column">
            <h3 class="ci-subtitle-small">CI</h3>
            <div class="ci-symbol-small">
              <img src="../../assets/images/wolf-logo.png" alt="Lang Holdings Symbol" class="ci-symbol">
            </div>
            <div class="ci-wordmark-small">LANG HOLDINGS</div>
          </div>
          <div class="ci-column">
            <h3 class="ci-subtitle-small">SYMBOL</h3>
            <div class="ci-symbol-display-small">
              <img src="../../assets/images/wolf-logo.png" alt="Lang Holdings Symbol" class="ci-symbol">
            </div>
          </div>
          <div class="ci-column">
            <h3 class="ci-subtitle-small">WORDMARK</h3>
            <div class="ci-wordmark-display-small">
              <div class="ci-wordmark">LANG HOLDINGS</div>
            </div>
          </div>
        </div>

        <!-- White Divider -->
        <hr class="ci-divider">

        <!-- CI Colors Section -->
        <div class="ci-colors-section">
          <div class="ci-color-group">
            <h3 class="ci-subtitle">Primary Colors</h3>
            <div class="ci-color-row">
              <div class="ci-color-item">
                <div class="ci-color-box black-primary">
                  <span class="color-text">Black</span>
                </div>
              </div>
              <div class="ci-color-item">
                <div class="ci-color-box white-primary">
                  <span class="color-text">White</span>
                </div>
              </div>
            </div>
          </div>

          <div class="ci-color-group">
            <h3 class="ci-subtitle">Accent Color</h3>
            <div class="ci-color-row">
              <div class="ci-color-item">
                <div class="ci-color-box gold-accent">
                  <span class="color-text">Gold</span>
                </div>
              </div>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- End of page -->
  </div>
</template>

<script>
import LeadershipCarousel from '../../components/LeadershipCarousel.vue'

export default {
  name: 'CompanyInfo',
  components: {
    LeadershipCarousel
  }
}
</script>

<style scoped>
.company-info {
  background-color: #000;
  color: #fff;
  min-height: 100vh;
}

/* Hero Header */
.hero-header {
  background-color: #000;
  color: #fff;
  padding: 150px 0 100px;
  text-align: center;
}

.hero-content {
  max-width: 1200px;
  margin: 0 auto;
  padding: 0 20px;
}

.hero-title {
  font-family: 'Times New Roman', serif;
  font-size: 3rem;
  font-weight: bold;
  letter-spacing: 2px;
  margin: 0 0 20px 0;
}

.hero-divider {
  width: 100px;
  height: 2px;
  background-color: #FFD700;
  margin: 0 auto;
}

/* Container */
.container {
  max-width: 1200px;
  margin: 0 auto;
  padding: 0 20px;
}

/* Section Styling */
.who-we-are,
.corporate-identity,
.brand-colors,
.leadership {
  padding: 80px 0;
}

.section-title {
  font-family: 'Orbitron', monospace;
  font-size: 2.5rem;
  font-weight: 600;
  margin-bottom: 40px;
  text-align: center;
  color: #FFD700;
}

.section-text {
  font-family: 'Times New Roman', serif;
  font-size: 1.1rem;
  line-height: 1.8;
  margin-bottom: 20px;
  color: #ccc;
}

/* Who We Are */
.content-wrapper {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 60px;
  align-items: center;
}

.image-placeholder {
  width: 100%;
  height: 400px;
  display: flex;
  align-items: center;
  justify-content: center;
  font-family: 'Orbitron', monospace;
  font-size: 1.5rem;
  color: #FFD700;
}

.hq-image {
  width: 100%;
  height: 100%;
  object-fit: cover;
  display: block;
}

/* Corporate Identity (CI) */
.corporate-identity {
  padding: 80px 0;
  background-color: #000;
}

.ci-intro {
  max-width: 800px;
  margin: 0 auto 80px;
  text-align: center;
}

.ci-intro-text {
  font-family: 'Times New Roman', serif;
  font-size: 1.1rem;
  line-height: 1.8;
  color: #ccc;
  margin: 0;
}

/* CI Divider */
.ci-divider {
  border: none;
  height: 1px;
  background-color: #fff;
  margin: 40px 0;
}

/* CI Details */
.ci-details {
  display: flex;
  justify-content: space-between;
  align-items: flex-start;
  gap: 40px;
  margin-bottom: 80px;
}

.ci-column {
  flex: 1;
  text-align: center;

}

.ci-symbol-small {
  margin-bottom: 20px;
  display: flex;
  justify-content: center;
}

.ci-symbol-small .ci-symbol {
  width: 100px;
  height: auto;
}

.ci-wordmark-small {
  font-family: 'Times New Roman', serif;
  font-size: 1.5rem;
  font-weight: bold;
  letter-spacing: 2px;
  color: #FFD700;
}

.ci-subtitle-small {
  font-family: 'Orbitron', monospace;
  font-size: 1.2rem;
  font-weight: 600;
  color: #ccc;
  margin-bottom: 20px;
  letter-spacing: 1px;
}

.ci-symbol-display-small {
  display: flex;
  justify-content: center;
  margin-bottom: 20px;
}

.ci-symbol-display-small .ci-symbol {
  width: 100px;
  height: auto;
}

.ci-wordmark-display-small {
  display: flex;
  justify-content: center;
  margin-bottom: 20px;
  margin-top: 40px;
}

.ci-wordmark-display-small .ci-wordmark {
  font-size: 1.5rem;
}

/* CI Section */
.ci-section {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 80px;
  margin-bottom: 100px;
}

.ci-subsection {
  text-align: center;
}

.ci-subtitle {
  font-family: 'Orbitron', monospace;
  font-size: 1.8rem;
  font-weight: 600;
  color: #ccc;
  margin-bottom: 40px;
  letter-spacing: 1px;
}

.ci-symbol-display {
  margin-bottom: 40px;
  display: flex;
  align-items: center;
  justify-content: center;
  min-height: 200px;
}

.ci-symbol {
  width: 150px;
  height: auto;
  filter: brightness(1.1);
}

.ci-wordmark-display {
  margin-bottom: 40px;
  display: flex;
  align-items: center;
  justify-content: center;
  min-height: 200px;
}

.ci-wordmark {
  font-family: 'Times New Roman', serif;
  font-size: 2rem;
  font-weight: bold;
  letter-spacing: 3px;
  color: #FFD700;
}

.ci-description {
  font-family: 'Times New Roman', serif;
  font-size: 1rem;
  line-height: 1.8;
  color: #ccc;
  margin: 0;
}

/* CI Colors Section */
.ci-colors-section {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 80px;
  margin-top: 100px;
}

.ci-color-group {
  text-align: center;
}

.ci-color-row {
  display: flex;
  justify-content: center;
  gap: 40px;
  margin-bottom: 40px;
}

.ci-color-item {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 15px;
}

.ci-color-box {
  position: relative;
  width: 120px;
  height: 120px;
  border-radius: 4px;
  border: 2px solid #333;
}

.color-text {
  position: absolute;
  top: 10px;
  left: 10px;
  font-size: 0.8rem;
  color: #ccc;
  font-family: 'Orbitron', monospace;
  font-weight: 600;
}

.white-primary .color-text {
  color: #000;
}

.gold-accent .color-text {
  color: #fff;
}

.black-primary {
  background-color: #000;
  border-color: #555;
}

.white-primary {
  background-color: #fff;
  border: none;
}

.gold-accent {
  background-color: #FFD700;
  border-color: #FFD700;
}

.ci-color-label {
  text-align: center;
}

.ci-color-name {
  font-family: 'Orbitron', monospace;
  font-size: 1rem;
  font-weight: 600;
  color: #fff;
  margin: 0 0 5px 0;
}

.ci-color-code {
  font-family: 'Times New Roman', serif;
  font-size: 0.9rem;
  color: #ccc;
  margin: 0;
}

/* Brand Colors */
.color-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
  gap: 40px;
  max-width: 800px;
  margin: 0 auto;
}

.color-item {
  text-align: center;
}

.color-swatch {
  width: 100px;
  height: 100px;
  border-radius: 8px;
  margin: 0 auto 15px;
  border: 2px solid #333;
}

.color-swatch.black {
  background-color: #000;
}

.color-swatch.white {
  background-color: #fff;
  border-color: #ccc;
}

.color-swatch.gray {
  background-color: #64748B;
}

.color-swatch.gold {
  background-color: #FFD700;
}

.color-name {
  font-family: 'Orbitron', monospace;
  font-size: 1.2rem;
  font-weight: 600;
  margin-bottom: 5px;
  color: #fff;
}

.color-code {
  font-family: 'Times New Roman', serif;
  font-size: 0.9rem;
  color: #ccc;
}

/* Leadership */
.leadership-content {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 60px;
  align-items: start;
}

.photo-placeholder {
  width: 100%;
  height: 400px;
  display: flex;
  align-items: center;
  justify-content: center;
  font-family: 'Orbitron', monospace;
  font-size: 1.2rem;
  color: #FFD700;
  background-color: #1a1a1a;
}

.leader-image {
  width: 100%;
  height: 100%;
  object-fit: cover;
  display: block;
}

/* Leadership */
.leadership {
  padding: 80px 0;
  background-color: #000;
}

.leadership-header {
  max-width: 1200px;
  margin: 0 auto;
  padding: 0 20px;
}

.leadership-header .section-title {
  margin-bottom: 60px;
}

/* Responsive Design */
@media (max-width: 768px) {
  .content-wrapper,
  .ci-content,
  .leadership-content {
    grid-template-columns: 1fr;
    gap: 40px;
  }
  
  .hero-title {
    font-size: 2rem;
  }
  
  .section-title {
    font-size: 2rem;
  }
  
  .color-grid {
    grid-template-columns: repeat(2, 1fr);
  }
}
</style>