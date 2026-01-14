<template>
  <div class="division-page">
    <!-- Hero Header -->
    <section class="hero-header">
      <div class="hero-content">
        <h1 class="hero-title">Division</h1>
        <div class="hero-divider"></div>
      </div>
    </section>

    <!-- Division Grid -->
    <section class="division-grid">
      <div class="container">
        <div class="subsidiaries">
          <!-- RZShotz -->
          <div class="subsidiary-card">
            <div class="card-image">
              <div class="image-placeholder">
                <span>RZShotz</span>
              </div>
            </div>
            <div class="card-content">
              <h3 class="subsidiary-name">RZShotz</h3>
              <p class="subsidiary-description">
                Creative content production and media services specializing in 
                high-quality visual storytelling and brand development.
              </p>
              <a href="#" class="view-more-btn">View More</a>
            </div>
          </div>

          <!-- 1077BR -->
          <div class="subsidiary-card">
            <div class="card-image">
              <div class="image-placeholder">
                <span>1077BR</span>
              </div>
            </div>
            <div class="card-content">
              <h3 class="subsidiary-name">1077BR</h3>
              <p class="subsidiary-description">
                Strategic business development and investment management 
                focused on emerging markets and innovative ventures.
              </p>
              <a href="#" class="view-more-btn">View More</a>
            </div>
          </div>

          <!-- Amerikin -->
          <div class="subsidiary-card">
            <div class="card-image">
              <div class="image-placeholder">
                <span>Amerikin</span>
              </div>
            </div>
            <div class="card-content">
              <h3 class="subsidiary-name">Amerikin</h3>
              <p class="subsidiary-description">
                Cultural exchange and international partnerships 
                bridging creative industries across global markets.
              </p>
              <a href="#" class="view-more-btn">View More</a>
            </div>
          </div>

          <!-- Lang Media -->
          <div class="subsidiary-card">
            <div class="card-image">
              <div class="image-placeholder">
                <span>Lang Media</span>
              </div>
            </div>
            <div class="card-content">
              <h3 class="subsidiary-name">Lang Media</h3>
              <p class="subsidiary-description">
                Digital media platform and content distribution 
                network connecting creators with global audiences.
              </p>
              <a href="#" class="view-more-btn">View More</a>
            </div>
          </div>
        </div>
      </div>
    </section>
  </div>
</template>

<script>
export default {
  name: 'Division'
}
</script>

<style scoped>
.division-page {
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

/* Division Grid */
.division-grid {
  padding: 80px 0;
}

.subsidiaries {
  display: grid;
  grid-template-columns: repeat(2, 1fr);
  gap: 40px;
  max-width: 1000px;
  margin: 0 auto;
}

.subsidiary-card {
  background-color: #111;
  border-radius: 12px;
  overflow: hidden;
  border: 1px solid #333;
  transition: all 0.3s ease;
}

.subsidiary-card:hover {
  transform: translateY(-5px);
  border-color: #FFD700;
  box-shadow: 0 10px 30px rgba(255, 215, 0, 0.2);
}

.card-image {
  height: 200px;
  background-color: #222;
  display: flex;
  align-items: center;
  justify-content: center;
}

.image-placeholder {
  font-family: 'Orbitron', monospace;
  font-size: 1.5rem;
  color: #FFD700;
  font-weight: 600;
}

.card-content {
  padding: 30px;
}

.subsidiary-name {
  font-family: 'Orbitron', monospace;
  font-size: 1.5rem;
  font-weight: 600;
  color: #FFD700;
  margin-bottom: 15px;
}

.subsidiary-description {
  font-family: 'Times New Roman', serif;
  font-size: 1rem;
  line-height: 1.6;
  color: #ccc;
  margin-bottom: 25px;
}

.view-more-btn {
  display: inline-block;
  background-color: #FFD700;
  color: #000;
  padding: 12px 24px;
  border-radius: 6px;
  text-decoration: none;
  font-family: 'Orbitron', monospace;
  font-weight: 600;
  font-size: 0.9rem;
  transition: all 0.3s ease;
  border: 2px solid #FFD700;
}

.view-more-btn:hover {
  background-color: transparent;
  color: #FFD700;
  transform: translateY(-2px);
}

/* Responsive Design */
@media (max-width: 768px) {
  .subsidiaries {
    grid-template-columns: 1fr;
    gap: 30px;
  }
  
  .hero-title {
    font-size: 2rem;
  }
}
</style>

