<template>
  <div class="apply-page">
    <!-- Section 1: Welcome Statement -->
    <section class="section section-welcome">
      <div class="section-content">
        <h1 class="welcome-question">Are You Supposed To Be Here?</h1>
        <div class="scroll-indicator">
          <span class="scroll-line"></span>
        </div>
      </div>
    </section>

    <!-- Section 2: Hidden Mission -->
    <section class="section section-mission">
      <div class="section-content">
        <h2 class="section-eyebrow">YOU ALREADY KNOW</h2>
        <p class="mission-text">
          We're not building a company.<br/>
          We're engineering an empire of systems, culture, and legacy.
        </p>
        <p class="mission-subtext">
          The ones who get it, get it.<br/>
          The ones who don't, this door was never meant for them.
        </p>
      </div>
    </section>

    <!-- Section 3: What We Don't Tolerate -->
    <section class="section section-dealbreakers">
      <div class="section-content">
        <h2 class="section-title">WHAT WE DON'T TOLERATE</h2>
        <div class="dealbreaker-grid">
          <div class="dealbreaker-item">
            <span class="dealbreaker-icon">×</span>
            <span class="dealbreaker-text">Ego without execution</span>
          </div>
          <div class="dealbreaker-item">
            <span class="dealbreaker-icon">×</span>
            <span class="dealbreaker-text">Excuses dressed as explanations</span>
          </div>
          <div class="dealbreaker-item">
            <span class="dealbreaker-icon">×</span>
            <span class="dealbreaker-text">Corporate theater</span>
          </div>
          <div class="dealbreaker-item">
            <span class="dealbreaker-icon">×</span>
            <span class="dealbreaker-text">Comfort over growth</span>
          </div>
          <div class="dealbreaker-item">
            <span class="dealbreaker-icon">×</span>
            <span class="dealbreaker-text">Titles over impact</span>
          </div>
          <div class="dealbreaker-item">
            <span class="dealbreaker-icon">×</span>
            <span class="dealbreaker-text">Clock-watchers</span>
          </div>
        </div>
        <p class="dealbreaker-note">
          If you felt uncomfortable reading this, good.<br/>
          This isn't the place for you.
        </p>
      </div>
    </section>

    <!-- Section 4: Who Thrives Here -->
    <section class="section section-thrive">
      <div class="section-content">
        <h2 class="section-title">WHO THRIVES HERE</h2>
        <div class="thrive-list">
          <div class="thrive-item">
            <span class="thrive-marker"></span>
            <p class="thrive-text">Obsessed with legacy, not likes</p>
          </div>
          <div class="thrive-item">
            <span class="thrive-marker"></span>
            <p class="thrive-text">Relentless learners who teach themselves first</p>
          </div>
          <div class="thrive-item">
            <span class="thrive-marker"></span>
            <p class="thrive-text">Builders who see chaos as raw material</p>
          </div>
          <div class="thrive-item">
            <span class="thrive-marker"></span>
            <p class="thrive-text">Street-smart minds with world-class discipline</p>
          </div>
          <div class="thrive-item">
            <span class="thrive-marker"></span>
            <p class="thrive-text">Those who move in silence but leave thunder</p>
          </div>
        </div>
        <p class="thrive-tagline">
          We don't hire people. We activate them.
        </p>
      </div>
    </section>

    <!-- Section 5: Open Paths -->
    <section class="section section-paths">
      <div class="section-content">
        <h2 class="section-eyebrow">PATHS, NOT POSITIONS</h2>
        <p class="paths-intro">
          We don't offer jobs. We offer entry points into something bigger.
        </p>
        <div class="paths-grid">
          <div class="path-card">
            <div class="path-number">01</div>
            <h3 class="path-name">BUILDER PATH</h3>
            <p class="path-desc">Engineering, development, systems architecture. You build what doesn't exist yet.</p>
          </div>
          <div class="path-card">
            <div class="path-number">02</div>
            <h3 class="path-name">CREATIVE PATH</h3>
            <p class="path-desc">Design, media, content. You make the invisible visible. You turn vision into visuals.</p>
          </div>
          <div class="path-card">
            <div class="path-number">03</div>
            <h3 class="path-name">SYSTEMS PATH</h3>
            <p class="path-desc">Strategy, operations, automation. You create the frameworks that scale empires.</p>
          </div>
          <div class="path-card">
            <div class="path-number">04</div>
            <h3 class="path-name">CULTURE PATH</h3>
            <p class="path-desc">Brand, community, voice. You shape perception. You move culture forward.</p>
          </div>
        </div>
      </div>
    </section>

    <!-- Section 6: Application Portal -->
    <section class="section section-apply">
      <div class="section-content">
        <h2 class="apply-intro">If you're still here...</h2>
        <p class="apply-subtext">
          We built this next part for you.<br/>
          This isn't an application. It's a first move.
        </p>
        <div class="apply-form-container">
          <form class="apply-form" @submit.prevent="submitApplication">
            <div class="form-group">
              <label class="form-label">FULL NAME</label>
              <input type="text" v-model="form.name" class="form-input" required />
            </div>
            <div class="form-group">
              <label class="form-label">EMAIL</label>
              <input type="email" v-model="form.email" class="form-input" required />
            </div>
            <div class="form-group">
              <label class="form-label">YOUR PATH</label>
              <select v-model="form.path" class="form-select" required>
                <option value="" disabled>Select your path</option>
                <option value="builder">Builder Path</option>
                <option value="creative">Creative Path</option>
                <option value="systems">Systems Path</option>
                <option value="culture">Culture Path</option>
              </select>
            </div>
            <div class="form-group">
              <label class="form-label">WHY YOU?</label>
              <textarea 
                v-model="form.why" 
                class="form-textarea" 
                rows="4"
                placeholder="Don't tell us what you've done. Tell us what you're going to do."
                required
              ></textarea>
            </div>
            <div class="form-group">
              <label class="form-label">PORTFOLIO / LINK (Optional)</label>
              <input type="url" v-model="form.portfolio" class="form-input" placeholder="https://" />
            </div>
            <button type="submit" class="submit-btn">
              <span class="btn-text">MAKE YOUR MOVE</span>
              <span class="btn-arrow">→</span>
            </button>
          </form>
        </div>
      </div>
    </section>

    <!-- Section 7: Vision Statement -->
    <section class="section section-vision">
      <div class="section-content">
        <div class="vision-closing">
          <p class="closing-text">
            Lang Holdings exists because someone refused to settle.<br/>
            Now we're looking for the next ones who refuse.
          </p>
        </div>
        <div class="logo-mark">LH</div>
      </div>
    </section>
  </div>
</template>

<script>
export default {
  name: 'Apply',
  data() {
    return {
      form: {
        name: '',
        email: '',
        path: '',
        why: '',
        portfolio: ''
      }
    }
  },
  methods: {
    submitApplication() {
      // Handle form submission
      console.log('Application submitted:', this.form)
      alert('Your application has been received. If you\'re meant to be here, we\'ll find you.')
      this.form = {
        name: '',
        email: '',
        path: '',
        why: '',
        portfolio: ''
      }
    }
  }
}
</script>

<style scoped>
.apply-page {
  background-color: #000;
  color: #fff;
  min-height: 100vh;
}

/* Section Base */
.section {
  min-height: auto;
  display: flex;
  align-items: center;
  justify-content: center;
  padding: 60px 20px;
  position: relative;
}

.section-content {
  max-width: 900px;
  width: 100%;
  text-align: center;
}

/* Section 1: Welcome */
.section-welcome {
  background: linear-gradient(180deg, #000 0%, #0a0a0a 100%);
  padding-top: 120px;
}

.welcome-question {
  font-family: 'Orbitron', monospace;
  font-size: 3.5rem;
  font-weight: 700;
  letter-spacing: 3px;
  margin: 0 0 15px 0;
  background: linear-gradient(135deg, #fff 0%, #888 100%);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
}

.welcome-subtext {
  font-family: 'Times New Roman', serif;
  font-size: 1.4rem;
  color: #666;
  line-height: 2;
  margin: 0;
}

.scroll-indicator {
  display: flex;
  justify-content: center;
  align-items: center;
  margin-top: 20px;
  height: 80px;
  overflow: hidden;
}

.scroll-line {
  display: block;
  width: 1px;
  height: 60px;
  background: linear-gradient(180deg, #FFD700 0%, transparent 100%);
  animation: scrollPulse 2s ease-in-out infinite;
}

@keyframes scrollPulse {
  0%, 100% { opacity: 0.3; transform: scaleY(1); }
  50% { opacity: 1; transform: scaleY(1.3); }
}

/* Section 2: Mission */
.section-mission {
  background-color: #050505;
}

.section-eyebrow {
  font-family: 'Orbitron', monospace;
  font-size: 0.85rem;
  font-weight: 600;
  color: #FFD700;
  letter-spacing: 6px;
  margin: 0 0 40px 0;
}

.mission-text {
  font-family: 'Times New Roman', serif;
  font-size: 2.2rem;
  font-weight: 400;
  line-height: 1.6;
  color: #fff;
  margin: 0 0 40px 0;
}

.mission-subtext {
  font-family: 'Times New Roman', serif;
  font-size: 1.1rem;
  color: #555;
  line-height: 2;
  margin: 0;
  font-style: italic;
}

/* Section 3: Dealbreakers */
.section-dealbreakers {
  background-color: #0a0a0a;
}

.section-title {
  font-family: 'Orbitron', monospace;
  font-size: 1.5rem;
  font-weight: 600;
  color: #fff;
  letter-spacing: 4px;
  margin: 0 0 60px 0;
}

.dealbreaker-grid {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 30px;
  margin-bottom: 50px;
}

.dealbreaker-item {
  display: flex;
  align-items: center;
  gap: 15px;
  padding: 20px;
  background-color: rgba(255, 0, 0, 0.03);
  border: 1px solid rgba(255, 0, 0, 0.1);
  border-radius: 4px;
}

.dealbreaker-icon {
  font-family: 'Orbitron', monospace;
  font-size: 1.5rem;
  color: #ff3333;
  font-weight: 700;
}

.dealbreaker-text {
  font-family: 'Times New Roman', serif;
  font-size: 1rem;
  color: #888;
  text-align: left;
}

.dealbreaker-note {
  font-family: 'Times New Roman', serif;
  font-size: 1rem;
  color: #444;
  line-height: 2;
  margin: 0;
  font-style: italic;
}

/* Section 4: Thrive */
.section-thrive {
  background-color: #050505;
}

.thrive-list {
  display: flex;
  flex-direction: column;
  gap: 25px;
  margin-bottom: 50px;
  max-width: 600px;
  margin-left: auto;
  margin-right: auto;
}

.thrive-item {
  display: flex;
  align-items: center;
  gap: 20px;
}

.thrive-marker {
  width: 12px;
  height: 12px;
  background-color: #FFD700;
  transform: rotate(45deg);
  flex-shrink: 0;
}

.thrive-text {
  font-family: 'Times New Roman', serif;
  font-size: 1.2rem;
  color: #ccc;
  margin: 0;
  text-align: left;
}

.thrive-tagline {
  font-family: 'Orbitron', monospace;
  font-size: 1.1rem;
  color: #FFD700;
  letter-spacing: 2px;
  margin: 0;
  padding-top: 20px;
  border-top: 1px solid rgba(255, 215, 0, 0.2);
  display: inline-block;
}

/* Section 5: Paths */
.section-paths {
  background-color: #000;
}

.paths-intro {
  font-family: 'Times New Roman', serif;
  font-size: 1.3rem;
  color: #777;
  margin: 0 0 60px 0;
}

.paths-grid {
  display: grid;
  grid-template-columns: repeat(2, 1fr);
  gap: 30px;
}

.path-card {
  background-color: #0a0a0a;
  border: 1px solid #222;
  padding: 40px 30px;
  text-align: left;
  transition: all 0.4s ease;
  position: relative;
  overflow: hidden;
}

.path-card::before {
  content: '';
  position: absolute;
  top: 0;
  left: 0;
  width: 3px;
  height: 0;
  background-color: #FFD700;
  transition: height 0.4s ease;
}

.path-card:hover {
  border-color: #FFD700;
  transform: translateY(-5px);
}

.path-card:hover::before {
  height: 100%;
}

.path-number {
  font-family: 'Orbitron', monospace;
  font-size: 0.75rem;
  color: #333;
  letter-spacing: 2px;
  margin-bottom: 15px;
}

.path-name {
  font-family: 'Orbitron', monospace;
  font-size: 1.1rem;
  font-weight: 600;
  color: #fff;
  letter-spacing: 2px;
  margin: 0 0 15px 0;
}

.path-desc {
  font-family: 'Times New Roman', serif;
  font-size: 1rem;
  color: #666;
  line-height: 1.7;
  margin: 0;
}

/* Section 6: Apply */
.section-apply {
  background: linear-gradient(180deg, #050505 0%, #0a0a0a 100%);
  min-height: auto;
  padding: 60px 20px;
}

.apply-intro {
  font-family: 'Orbitron', monospace;
  font-size: 2rem;
  font-weight: 600;
  color: #fff;
  margin: 0 0 20px 0;
}

.apply-subtext {
  font-family: 'Times New Roman', serif;
  font-size: 1.2rem;
  color: #666;
  line-height: 1.8;
  margin: 0 0 60px 0;
}

.apply-form-container {
  max-width: 500px;
  margin: 0 auto;
}

.apply-form {
  display: flex;
  flex-direction: column;
  gap: 30px;
}

.form-group {
  display: flex;
  flex-direction: column;
  gap: 10px;
  text-align: left;
}

.form-label {
  font-family: 'Orbitron', monospace;
  font-size: 0.75rem;
  color: #FFD700;
  letter-spacing: 2px;
}

.form-input,
.form-select,
.form-textarea {
  background-color: #111;
  border: 1px solid #333;
  color: #fff;
  font-family: 'Times New Roman', serif;
  font-size: 1rem;
  padding: 15px;
  border-radius: 4px;
  transition: border-color 0.3s ease;
}

.form-input:focus,
.form-select:focus,
.form-textarea:focus {
  outline: none;
  border-color: #FFD700;
}

.form-select {
  cursor: pointer;
}

.form-select option {
  background-color: #111;
  color: #fff;
}

.form-textarea {
  resize: vertical;
  min-height: 120px;
}

.form-textarea::placeholder {
  color: #444;
  font-style: italic;
}

.submit-btn {
  background-color: #FFD700;
  color: #000;
  border: none;
  padding: 18px 40px;
  font-family: 'Orbitron', monospace;
  font-size: 0.9rem;
  font-weight: 600;
  letter-spacing: 2px;
  cursor: pointer;
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 15px;
  transition: all 0.3s ease;
  margin-top: 20px;
}

.submit-btn:hover {
  background-color: #fff;
  transform: translateY(-2px);
  box-shadow: 0 10px 30px rgba(255, 215, 0, 0.3);
}

.btn-arrow {
  font-size: 1.2rem;
  transition: transform 0.3s ease;
}

.submit-btn:hover .btn-arrow {
  transform: translateX(5px);
}

/* Section 7: Vision */
.section-vision {
  background-color: #000;
  min-height: auto;
  padding: 60px 20px;
}

.vision-quote {
  margin-bottom: 60px;
}

.quote-text {
  font-family: 'Times New Roman', serif;
  font-size: 2rem;
  font-style: italic;
  color: #fff;
  line-height: 1.6;
  margin: 0 0 20px 0;
}

.quote-source {
  font-family: 'Orbitron', monospace;
  font-size: 0.8rem;
  color: #FFD700;
  letter-spacing: 2px;
}

.vision-closing {
  margin-bottom: 30px;
}

.closing-text {
  font-family: 'Times New Roman', serif;
  font-size: 1.2rem;
  color: #555;
  line-height: 2;
  margin: 0;
}

.logo-mark {
  font-family: 'Orbitron', monospace;
  font-size: 1.5rem;
  font-weight: 700;
  color: #fff;
  letter-spacing: 4px;
}

/* Responsive */
@media (max-width: 768px) {
  .welcome-question {
    font-size: 2rem;
  }

  .welcome-subtext {
    font-size: 1.1rem;
  }

  .mission-text {
    font-size: 1.5rem;
  }

  .dealbreaker-grid {
    grid-template-columns: 1fr;
  }

  .paths-grid {
    grid-template-columns: 1fr;
  }

  .section-title {
    font-size: 1.2rem;
  }

  .quote-text {
    font-size: 1.5rem;
  }
}
</style>
