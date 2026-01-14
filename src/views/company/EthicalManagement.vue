<template>
  <div class="ethical-management">
    <!-- Hero Header -->
    <section class="hero-header">
      <div class="hero-content">
        <h1 class="hero-title">Ethical Management</h1>
        <h2 class="hero-subtitle">Lang Holdings Code of Ethics & Ethical Practices</h2>
        <div class="hero-divider"></div>
      </div>
    </section>

    <!-- Ethics Content -->
    <section class="ethics-content">
      <div class="container">
        <!-- Company's Commitment -->
        <div class="ethics-section">
          <h3 class="section-title">Company's Commitment</h3>
          <div class="section-content">
            <p class="ethics-text">
              Lang Holdings is committed to conducting business with the highest standards of 
              integrity, transparency, and ethical behavior. We believe that ethical business 
              practices are not just a legal requirement, but a fundamental cornerstone of 
              sustainable success and stakeholder trust.
            </p>
            <p class="ethics-text">
              Our commitment extends beyond compliance to creating a culture where ethical 
              decision-making is embedded in every aspect of our operations, from strategic 
              planning to daily interactions with stakeholders.
            </p>
          </div>
        </div>

        <!-- Employee's Pledge -->
        <div class="ethics-section">
          <h3 class="section-title">Employee's Pledge</h3>
          <div class="section-content">
            <p class="ethics-text">
              Every Lang Holdings employee pledges to uphold our core values of integrity, 
              respect, and excellence. We commit to making decisions that reflect our ethical 
              standards, even when faced with difficult choices or competing priorities.
            </p>
            <p class="ethics-text">
              Our employees are empowered to speak up about ethical concerns and are protected 
              when doing so. We believe that ethical behavior starts with individual commitment 
              and grows through collective action.
            </p>
          </div>
        </div>

        <!-- Collective Effort -->
        <div class="ethics-section">
          <h3 class="section-title">Collective Effort</h3>
          <div class="section-content">
            <p class="ethics-text">
              Ethical excellence is not achieved in isolation. It requires the collective effort 
              of all stakeholders—employees, partners, investors, and the communities we serve. 
              We work together to create an environment where ethical practices flourish.
            </p>
            <p class="ethics-text">
              Through regular training, open communication, and continuous improvement, 
              we build a culture where ethical behavior is not just expected, but celebrated 
              as a source of competitive advantage and long-term value creation.
            </p>
          </div>
        </div>

        <!-- Code of Ethics Summary -->
        <div class="ethics-section">
          <h3 class="section-title">Code of Ethics Summary</h3>
          <div class="section-content">
            <div class="ethics-principles">
              <div class="principle-item">
                <h4 class="principle-title">Integrity</h4>
                <p class="principle-text">We act with honesty and transparency in all our dealings.</p>
              </div>
              <div class="principle-item">
                <h4 class="principle-title">Respect</h4>
                <p class="principle-text">We treat all stakeholders with dignity and fairness.</p>
              </div>
              <div class="principle-item">
                <h4 class="principle-title">Excellence</h4>
                <p class="principle-text">We strive for the highest standards in everything we do.</p>
              </div>
              <div class="principle-item">
                <h4 class="principle-title">Accountability</h4>
                <p class="principle-text">We take responsibility for our actions and decisions.</p>
              </div>
            </div>
          </div>
        </div>

        <!-- Download Button -->
        <div class="download-section">
          <a href="/Lang%20Holdings%20-%20Code%20of%20Ethics.pdf" 
             class="download-btn" 
             target="_blank">
            Download the Code of Ethics (PDF)
          </a>
        </div>
      </div>
    </section>
  </div>
</template>

<script>
export default {
  name: 'EthicalManagement'
}
</script>

<style scoped>
.ethical-management {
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
  margin: 0 0 20px 0;
  font-weight: 400;
}

.hero-divider {
  width: 100px;
  height: 2px;
  background-color: #FFD700;
  margin: 0 auto;
}

/* Container */
.container {
  max-width: 1000px;
  margin: 0 auto;
  padding: 0 20px;
}

/* Ethics Content */
.ethics-content {
  padding: 80px 0;
}

.ethics-section {
  margin-bottom: 60px;
  padding-bottom: 40px;
  border-bottom: 1px solid #fff;
}

.ethics-section:last-of-type {
  border-bottom: none;
}

.section-title {
  font-family: 'Orbitron', monospace;
  font-size: 2rem;
  font-weight: 600;
  color: #FFD700;
  margin-bottom: 30px;
}

.section-content {
  max-width: 800px;
}

.ethics-text {
  font-family: 'Times New Roman', serif;
  font-size: 1.1rem;
  line-height: 1.8;
  color: #ccc;
  margin-bottom: 20px;
}

.ethics-principles {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
  gap: 30px;
  margin-top: 20px;
}

.principle-item {
  background-color: #111;
  padding: 25px;
  border-radius: 8px;
  border: 1px solid #333;
  transition: all 0.3s ease;
}

.principle-item:hover {
  border-color: #FFD700;
  transform: translateY(-2px);
}

.principle-title {
  font-family: 'Orbitron', monospace;
  font-size: 1.3rem;
  font-weight: 600;
  color: #FFD700;
  margin-bottom: 10px;
}

.principle-text {
  font-family: 'Times New Roman', serif;
  font-size: 1rem;
  line-height: 1.6;
  color: #ccc;
  margin: 0;
}

/* Download Section */
.download-section {
  text-align: center;
  margin-top: 60px;
  padding-top: 40px;
  border-top: 1px solid #fff;
}

.download-btn {
  display: inline-block;
  background-color: #FFD700;
  color: #000;
  padding: 15px 30px;
  border-radius: 8px;
  text-decoration: none;
  font-family: 'Orbitron', monospace;
  font-weight: 600;
  font-size: 1rem;
  transition: all 0.3s ease;
  border: 2px solid #FFD700;
}

.download-btn:hover {
  background-color: transparent;
  color: #FFD700;
  transform: translateY(-2px);
  box-shadow: 0 5px 15px rgba(255, 215, 0, 0.3);
}

/* Responsive Design */
@media (max-width: 768px) {
  .hero-title {
    font-size: 2rem;
  }
  
  .section-title {
    font-size: 1.5rem;
  }
  
  .ethics-principles {
    grid-template-columns: 1fr;
  }
}
</style>