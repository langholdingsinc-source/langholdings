<template>
  <div class="related-links-page">
    <div class="page-header">
      <h1 class="page-title">RELATED LINKS</h1>
    </div>

    <div class="links-container">
      <!-- MEDIA Section -->
      <div class="category-section">
        <h2 class="category-title">MEDIA</h2>
        <div class="company-grid">
          <a 
            href="https://rzshotz.com" 
            target="_blank" 
            rel="noopener noreferrer"
            class="company-box"
          >
            <span class="company-name">RZSHOTZ</span>
          </a>
          <a 
            href="https://langmediasystems.com" 
            target="_blank" 
            rel="noopener noreferrer"
            class="company-box"
          >
            <span class="company-name">LANG MEDIA</span>
          </a>
        </div>
      </div>

      <!-- DEVELOPMENT Section -->
      <div class="category-section">
        <h2 class="category-title">DEVELOPMENT</h2>
        <div class="company-grid">
          <a 
            href="https://amerikin.com" 
            target="_blank" 
            rel="noopener noreferrer"
            class="company-box"
          >
            <span class="company-name">AMERIKIN</span>
          </a>
        </div>
      </div>

      <!-- FASHION Section -->
      <div class="category-section">
        <h2 class="category-title">FASHION</h2>
        <div class="company-grid">
          <a 
            href="https://1077-br.com/" 
            target="_blank" 
            rel="noopener noreferrer"
            class="company-box"
          >
            <span class="company-name">1077BR</span>
          </a>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
</script>

<style scoped>
.related-links-page {
  min-height: 100vh;
  background-color: #000;
  padding: 120px 20px 80px;
}

.page-header {
  text-align: center;
  margin-bottom: 60px;
}

.page-title {
  font-family: 'Orbitron', monospace;
  font-size: 2.5rem;
  font-weight: 700;
  color: #fff;
  letter-spacing: 4px;
  margin: 0;
}

.links-container {
  max-width: 1200px;
  margin: 0 auto;
}

.category-section {
  margin-bottom: 60px;
}

.category-title {
  font-family: 'Orbitron', monospace;
  font-size: 1rem;
  font-weight: 600;
  color: #FFD700;
  letter-spacing: 3px;
  margin: 0 0 20px 0;
  padding-bottom: 10px;
  border-bottom: 1px solid rgba(255, 215, 0, 0.3);
}

.company-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(280px, 1fr));
  gap: 20px;
}

.company-box {
  display: flex;
  align-items: center;
  justify-content: center;
  height: 120px;
  background-color: #fff;
  text-decoration: none;
  position: relative;
  overflow: hidden;
  transition: all 0.3s ease;
}

.company-box::before {
  content: '';
  position: absolute;
  top: 0;
  left: -100%;
  width: 100%;
  height: 100%;
  background-color: #FFD700;
  transition: left 0.4s ease;
  z-index: 1;
}

.company-box:hover::before {
  left: 0;
}

.company-name {
  font-family: 'Orbitron', monospace;
  font-size: 1.2rem;
  font-weight: 700;
  color: #000;
  letter-spacing: 2px;
  text-transform: uppercase;
  position: relative;
  z-index: 2;
  transition: color 0.3s ease;
}

.company-box:hover .company-name {
  color: #000;
}

/* Responsive */
@media (max-width: 768px) {
  .page-title {
    font-size: 1.8rem;
  }

  .company-grid {
    grid-template-columns: 1fr;
  }

  .company-box {
    height: 100px;
  }
}
</style>
