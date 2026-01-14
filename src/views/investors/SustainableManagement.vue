<template>
  <div class="sustainable-management">
    <!-- Hero Header -->
    <section class="hero-header">
      <div class="hero-content">
        <h1 class="hero-title">Sustainable Management</h1>
        <img src="/top_tit_img_09.png" alt="Sustainable Management Image" class="hero-image" />
        <h2 class="hero-subtitle">For Sustainable Entertainment</h2>
        <div class="hero-divider"></div>
      </div>
    </section>

    <!-- Sustainability Content -->
    <section class="sustainability-content">
      <div class="container">
        <!-- Think Forward -->
        <div class="sustainability-section">
          <div class="section-header">
            <h3 class="section-title">THINK FORWARD FOR FAN'S LIFESTYLE</h3>
            <div class="gold-line"></div>
          </div>
          <div class="section-content">
            <p class="sustainability-text">
              Lang Holdings champions ideas that honor today's supporters and future generations. 
              We turn our principles into sustainable action to enrich daily lives and experiences.
            </p>
          </div>
        </div>

        <!-- Create Possibilities -->
        <div class="sustainability-section">
          <div class="section-header">
            <h3 class="section-title">CREATE POSSIBILITIES WITH THE COMMUNITY</h3>
            <div class="gold-line"></div>
          </div>
          <div class="section-content">
            <p class="sustainability-text">
              We collaborate with artists, investors, and communities to build a future of 
              shared growth and creative prosperity.
            </p>
          </div>
        </div>

        <!-- Lead Industries -->
        <div class="sustainability-section">
          <div class="section-header">
            <h3 class="section-title">LEAD INDUSTRIES BY THE STANDARD</h3>
            <div class="gold-line"></div>
          </div>
          <div class="section-content">
            <p class="sustainability-text">
              Through transparent governance and adherence to principle, Lang Holdings sets 
              a standard for sustainable business and entertainment culture.
            </p>
          </div>
        </div>
      </div>
    </section>
  </div>
</template>

<script>
export default {
  name: 'SustainableManagement'
}
</script>

<style scoped>
.sustainable-management {
  background-color: #000;
  color: #fff;
  min-height: 100vh;
}

/* Hero Header */
.hero-header {
  background-color: #000;
  color: #fff;
  padding: 80px 0 40px;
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
  margin: 0 0 15px 0;
}

.hero-subtitle {
  font-family: 'Orbitron', monospace;
  font-size: 1.2rem;
  color: #FFD700;
  margin: 150px 0 10px 0;
  font-weight: 400;
}

.hero-divider {
  width: 100px;
  height: 2px;
  background-color: #FFD700;
  margin: 0 auto 40px auto;
}

.hero-image {
  width: 1038px;
  height: 194px;
  object-fit: contain;
  margin: 20px auto;
  display: block;
}

/* Container */
.container {
  max-width: 1000px;
  margin: 0 auto;
  padding: 0 20px;
}

/* Sustainability Content */
.sustainability-content {
  padding: 80px 0;
}

.sustainability-section {
  margin-bottom: 80px;
  padding: 60px 0;
  border-bottom: 1px solid #333;
  position: relative;
}

.sustainability-section:last-child {
  border-bottom: none;
}

.section-header {
  margin-bottom: 40px;
  position: relative;
}

.section-title {
  font-family: 'Orbitron', monospace;
  font-size: 1.8rem;
  font-weight: 600;
  color: #FFD700;
  margin-bottom: 20px;
  line-height: 1.3;
  letter-spacing: 1px;
}

.gold-line {
  width: 60px;
  height: 3px;
  background-color: #FFD700;
  margin-top: 15px;
}

.section-content {
  max-width: 800px;
}

.sustainability-text {
  font-family: 'Times New Roman', serif;
  font-size: 1.3rem;
  line-height: 1.8;
  color: #fff;
  margin: 0;
  font-weight: 400;
}

/* Full-width sections */
.sustainability-section:nth-child(odd) {
  background-color: #0a0a0a;
  margin-left: -20px;
  margin-right: -20px;
  padding-left: 20px;
  padding-right: 20px;
}

.sustainability-section:nth-child(even) {
  background-color: #111;
  margin-left: -20px;
  margin-right: -20px;
  padding-left: 20px;
  padding-right: 20px;
}

/* Responsive Design */
@media (max-width: 768px) {
  .hero-title {
    font-size: 2rem;
  }
  
  .section-title {
    font-size: 1.4rem;
  }
  
  .sustainability-text {
    font-size: 1.1rem;
  }
  
  .sustainability-section {
    padding: 40px 0;
    margin-bottom: 60px;
  }
}

@media (max-width: 480px) {
  .section-title {
    font-size: 1.2rem;
  }
  
  .sustainability-text {
    font-size: 1rem;
  }
}
</style>

