<template>
  <div class="dna-page">
    <!-- Hero Section -->
    <section class="dna-hero">
      <div class="hero-content">
        <h1 class="hero-title">
          Lang DNA guides us<br/>
          through our behaviors and<br/>
          value-driven decisions.
        </h1>
      </div>
      
      <!-- Animated Geometric Shapes -->
      <div class="geometric-container">
        <!-- Top Right Cluster -->
        <div class="shape square shape-1"></div>
        <div class="shape square shape-2"></div>
        <div class="shape square-outline shape-3"></div>
        <div class="shape circle shape-4"></div>
        <div class="shape square shape-5"></div>
        <div class="shape line-h shape-6"></div>
        <div class="shape line-h shape-7"></div>
        <div class="shape square-small shape-8"></div>
        <div class="shape square-small shape-9"></div>
        <div class="shape circle-outline shape-10"></div>
        <div class="shape square shape-11"></div>
        <div class="shape diamond shape-12"></div>
        <div class="shape square-outline shape-13"></div>
        <div class="shape circle-small shape-14"></div>
        <div class="shape line-v shape-15"></div>
        <div class="shape square-gold shape-16"></div>
        <div class="shape circle-gold shape-17"></div>
        <div class="shape square-small shape-18"></div>
      </div>
    </section>

    <!-- Values Section -->
    <section class="dna-values">
      <div class="values-container">
        <!-- Value 1: Vision -->
        <div class="value-column">
          <span class="value-label">VISION</span>
          <h3 class="value-title">Who we are looking for</h3>
          <p class="value-text">
            We look for self-driven people who truly love what they do 
            and focus on creating the best content, product, or service within 
            their area of expertise, aiming to outperform any standards. 
            They never give up even when they are met with adversity, 
            and strive to solve the core issue at hand, always making 
            new attempts for continuous improvement. A passionate 
            person is ever curious and is committed to finding answers 
            for issues not only regarding their own field of work, but 
            also related work, the method of work, and their 
            surrounding environment, and goes that extra mile to seek 
            out better solutions and environments with a positive 
            mindset.
          </p>
        </div>

        <!-- Value 2: Autonomy -->
        <div class="value-column">
          <span class="value-label">AUTONOMY</span>
          <h3 class="value-title">How we work</h3>
          <p class="value-text">
            Our company respects the different experiences and ideas 
            of all our members and encourages horizontal 
            communication. Openly sharing information, experiences 
            and feedback with everyone leads to excellence. Every 
            member is given full authority and responsibility needed to 
            accomplish what they strive for. The company encourages 
            all members who aim to actively expand their area of work 
            and grow, and aspires for success achieved through the 
            growth of individual members.
          </p>
        </div>

        <!-- Value 3: Trust -->
        <div class="value-column">
          <span class="value-label">TRUST</span>
          <h3 class="value-title">Our attitude towards each other</h3>
          <p class="value-text">
            We work together, believing that we can "Win Together". 
            We sincerely believe in and identify with the company's 
            mission and vision, and cooperate without conditions in 
            order to reach our collective goal. We encourage 
            constructive differences of opinion that will inevitably occur 
            in the process of cooperation, and we strive to have 
            courageous, bold discussions in a way that can bring about 
            productive conclusions.
          </p>
        </div>
      </div>
    </section>

    <!-- Apply CTA Section -->
    <section class="dna-cta">
      <div class="cta-content">
        <p class="cta-text">Find out about your future career opportunities.</p>
        <button class="cta-button" @click="goToApply">Apply</button>
      </div>
    </section>
  </div>
</template>

<script>
export default {
  name: 'LangDNA',
  emits: ['navigate'],
  methods: {
    goToApply() {
      this.$emit('navigate', 'apply')
    }
  }
}
</script>

<style scoped>
.dna-page {
  background-color: #000;
  color: #fff;
  min-height: 100vh;
}

/* Hero Section */
.dna-hero {
  position: relative;
  padding: 180px 40px 80px;
  min-height: 500px;
  overflow: hidden;
  display: flex;
  align-items: center;
}

.hero-content {
  max-width: 600px;
  position: relative;
  z-index: 2;
  margin-left: 5%;
}

.hero-title {
  font-family: 'Times New Roman', serif;
  font-size: 3rem;
  font-weight: 700;
  line-height: 1.3;
  color: #fff;
  margin: 0;
}

/* Geometric Shapes Container */
.geometric-container {
  position: absolute;
  top: 100px;
  right: 0;
  width: 55%;
  height: calc(100% - 100px);
  pointer-events: none;
  z-index: 1;
}

/* Base Shape Styles */
.shape {
  position: absolute;
  animation-timing-function: ease-in-out;
  animation-iteration-count: infinite;
}

.square {
  width: 40px;
  height: 40px;
  background-color: #fff;
}

.square-small {
  width: 20px;
  height: 20px;
  background-color: #fff;
}

.square-outline {
  width: 50px;
  height: 50px;
  border: 3px solid #fff;
  background-color: transparent;
}

.square-gold {
  width: 35px;
  height: 35px;
  background-color: #FFD700;
}

.circle {
  width: 60px;
  height: 60px;
  border-radius: 50%;
  background-color: #fff;
}

.circle-small {
  width: 25px;
  height: 25px;
  border-radius: 50%;
  background-color: #fff;
}

.circle-outline {
  width: 80px;
  height: 80px;
  border-radius: 50%;
  border: 3px solid #fff;
  background-color: transparent;
}

.circle-gold {
  width: 30px;
  height: 30px;
  border-radius: 50%;
  background-color: #FFD700;
}

.diamond {
  width: 30px;
  height: 30px;
  background-color: #fff;
  transform: rotate(45deg);
}

.line-h {
  width: 80px;
  height: 3px;
  background-color: #fff;
}

.line-v {
  width: 3px;
  height: 60px;
  background-color: #fff;
}

/* Shape Positions & Animations */
.shape-1 {
  top: 15%;
  right: 35%;
  animation: float1 4s infinite;
}

.shape-2 {
  top: 10%;
  right: 25%;
  animation: float2 5s infinite;
}

.shape-3 {
  top: 25%;
  right: 20%;
  animation: rotate1 8s infinite;
}

.shape-4 {
  top: 30%;
  right: 40%;
  animation: float3 6s infinite;
}

.shape-5 {
  top: 8%;
  right: 15%;
  animation: float1 4.5s infinite;
}

.shape-6 {
  top: 20%;
  right: 30%;
  animation: slide1 5s infinite;
}

.shape-7 {
  top: 45%;
  right: 25%;
  animation: slide2 6s infinite;
}

.shape-8 {
  top: 50%;
  right: 35%;
  animation: float2 4s infinite;
}

.shape-9 {
  top: 55%;
  right: 15%;
  animation: float1 5.5s infinite;
}

.shape-10 {
  top: 40%;
  right: 10%;
  animation: pulse1 4s infinite;
}

.shape-11 {
  top: 60%;
  right: 28%;
  animation: float3 5s infinite;
}

.shape-12 {
  top: 35%;
  right: 5%;
  animation: rotate2 6s infinite;
}

.shape-13 {
  top: 65%;
  right: 8%;
  animation: rotate1 7s infinite;
}

.shape-14 {
  top: 70%;
  right: 22%;
  animation: float2 4.5s infinite;
}

.shape-15 {
  top: 48%;
  right: 45%;
  animation: slide3 5s infinite;
}

.shape-16 {
  top: 22%;
  right: 8%;
  animation: float1 6s infinite;
}

.shape-17 {
  top: 75%;
  right: 35%;
  animation: pulse1 5s infinite;
}

.shape-18 {
  top: 12%;
  right: 45%;
  animation: float3 4s infinite;
}

/* Animations */
@keyframes float1 {
  0%, 100% { transform: translateY(0); }
  50% { transform: translateY(-15px); }
}

@keyframes float2 {
  0%, 100% { transform: translateY(0) translateX(0); }
  50% { transform: translateY(-10px) translateX(5px); }
}

@keyframes float3 {
  0%, 100% { transform: translateY(0) translateX(0); }
  50% { transform: translateY(10px) translateX(-5px); }
}

@keyframes rotate1 {
  0%, 100% { transform: rotate(0deg); }
  50% { transform: rotate(15deg); }
}

@keyframes rotate2 {
  0% { transform: rotate(45deg); }
  50% { transform: rotate(60deg); }
  100% { transform: rotate(45deg); }
}

@keyframes slide1 {
  0%, 100% { transform: translateX(0); }
  50% { transform: translateX(10px); }
}

@keyframes slide2 {
  0%, 100% { transform: translateX(0); }
  50% { transform: translateX(-10px); }
}

@keyframes slide3 {
  0%, 100% { transform: translateY(0); }
  50% { transform: translateY(15px); }
}

@keyframes pulse1 {
  0%, 100% { transform: scale(1); opacity: 1; }
  50% { transform: scale(1.1); opacity: 0.8; }
}

/* Values Section */
.dna-values {
  padding: 80px 40px;
  background-color: #000;
}

.values-container {
  max-width: 1200px;
  margin: 0 auto;
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 60px;
}

.value-column {
  text-align: left;
}

.value-label {
  font-family: 'Orbitron', monospace;
  font-size: 0.75rem;
  font-weight: 600;
  color: #FFD700;
  letter-spacing: 2px;
  display: block;
  margin-bottom: 15px;
}

.value-title {
  font-family: 'Times New Roman', serif;
  font-size: 1.3rem;
  font-weight: 700;
  color: #fff;
  margin: 0 0 20px 0;
}

.value-text {
  font-family: 'Times New Roman', serif;
  font-size: 0.95rem;
  color: #aaa;
  line-height: 1.8;
  margin: 0;
}

/* CTA Section */
.dna-cta {
  background-color: #000;
  padding: 80px 40px;
}

.cta-content {
  max-width: 1200px;
  margin: 0 auto;
  display: flex;
  flex-direction: column;
  justify-content: center;
  align-items: center;
  gap: 30px;
}

.cta-text {
  font-family: 'Times New Roman', serif;
  font-size: 1rem;
  color: #fff;
  margin: 0;
}

.cta-button {
  background-color: transparent;
  color: #fff;
  border: 1px solid #fff;
  padding: 12px 40px;
  font-family: 'Orbitron', monospace;
  font-size: 0.85rem;
  font-weight: 500;
  letter-spacing: 1px;
  cursor: pointer;
  transition: all 0.3s ease;
}

.cta-button:hover {
  background-color: #FFD700;
  border-color: #FFD700;
  color: #000;
}

/* Responsive */
@media (max-width: 968px) {
  .values-container {
    grid-template-columns: 1fr;
    gap: 40px;
  }

  .hero-title {
    font-size: 2rem;
  }

  .geometric-container {
    width: 40%;
    opacity: 0.5;
  }
}

@media (max-width: 768px) {
  .dna-hero {
    padding: 100px 20px 60px;
  }

  .hero-title {
    font-size: 1.8rem;
  }

  .dna-values {
    padding: 60px 20px;
  }

  .cta-content {
    flex-direction: column;
    gap: 20px;
    text-align: center;
  }

  .geometric-container {
    display: none;
  }
}
</style>
