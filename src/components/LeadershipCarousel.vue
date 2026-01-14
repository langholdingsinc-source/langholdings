<template>
  <div class="leadership-carousel">
    <div class="carousel-container">
      <div class="carousel-track" :style="{ transform: `translateX(-${currentIndex * 100}%)` }">
        <div v-for="(member, index) in members" :key="index" class="carousel-slide">
          <div class="member-image-wrapper">
            <img :src="member.image" :alt="member.name" class="member-image" />
          </div>
          <div class="member-info">
            <h3 class="member-name">{{ member.name }}</h3>
            <p class="member-title">{{ member.title }}</p>
          </div>
        </div>
      </div>
    </div>

    <!-- Navigation Buttons -->
    <button class="carousel-btn prev-btn" @click="prevSlide" aria-label="Previous member">
      <span class="arrow">‹</span>
    </button>
    <button class="carousel-btn next-btn" @click="nextSlide" aria-label="Next member">
      <span class="arrow">›</span>
    </button>

    <!-- Dots Indicator -->
    <div class="carousel-dots">
      <button
        v-for="(member, index) in members"
        :key="index"
        class="dot"
        :class="{ active: index === currentIndex }"
        @click="currentIndex = index"
        :aria-label="`Go to ${member.name}`"
      ></button>
    </div>
  </div>
</template>

<script setup>
import { ref } from 'vue'

const members = [
  {
    name: 'Landon Rodriguez',
    title: 'Founder & CEO',
    image: '/Landon Rodriguez Headshot.jpeg'
  },
  {
    name: 'Reuben Tshuva',
    title: 'Co-Founder',
    image: '/Reuben Tshuva Headshot.jpeg'
  },
  {
    name: 'Amit Machluf',
    title: 'Chief Strategy Officer',
    image: '/Amit Machluf Headshot.jpeg'
  },
  {
    name: 'Paul Hoffman',
    title: 'Advisor',
    image: '/Paul_7472.jpeg'
  }
]

const currentIndex = ref(0)

const nextSlide = () => {
  currentIndex.value = (currentIndex.value + 1) % members.length
}

const prevSlide = () => {
  currentIndex.value = (currentIndex.value - 1 + members.length) % members.length
}

// Keyboard navigation
const handleKeyPress = (e) => {
  if (e.key === 'ArrowRight') nextSlide()
  if (e.key === 'ArrowLeft') prevSlide()
}

if (typeof window !== 'undefined') {
  window.addEventListener('keydown', handleKeyPress)
}
</script>

<style scoped>
.leadership-carousel {
  width: 100%;
  background-color: #000;
  padding: 60px 0;
  position: relative;
}

.carousel-container {
  width: 100%;
  max-width: 100%;
  margin: 0 auto;
  padding: 0;
  overflow: hidden;
}

.carousel-track {
  display: flex;
  transition: transform 0.5s cubic-bezier(0.4, 0, 0.2, 1);
}

.carousel-slide {
  min-width: 100%;
  width: 100%;
  box-sizing: border-box;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  padding: 0;
}

.member-image-wrapper {
  width: 100%;
  max-width: 480px;
  aspect-ratio: 16 / 9;
  margin: 0 auto 30px;
  overflow: hidden;
  border-radius: 4px;
}

.member-image {
  width: 100%;
  height: 100%;
  object-fit: cover;
  display: block;
}

.member-info {
  text-align: center;
}

.member-name {
  font-family: 'Orbitron', monospace;
  font-size: 2.5rem;
  font-weight: 600;
  color: #fff;
  margin: 0 0 10px 0;
  letter-spacing: 1px;
}

.member-title {
  font-family: 'Times New Roman', serif;
  font-size: 1.3rem;
  color: #ccc;
  margin: 0;
  letter-spacing: 0.5px;
}

/* Navigation Buttons */
.carousel-btn {
  position: absolute;
  top: 50%;
  transform: translateY(-50%);
  width: 50px;
  height: 50px;
  background-color: rgba(255, 215, 0, 0.1);
  border: 2px solid #FFD700;
  color: #FFD700;
  cursor: pointer;
  font-size: 28px;
  display: flex;
  align-items: center;
  justify-content: center;
  transition: all 0.3s ease;
  z-index: 10;
}

.carousel-btn:hover {
  background-color: rgba(255, 215, 0, 0.2);
  box-shadow: 0 0 10px rgba(255, 215, 0, 0.5);
}

.carousel-btn:active {
  transform: translateY(-50%) scale(0.95);
}

.prev-btn {
  left: 20px;
}

.next-btn {
  right: 20px;
}

.arrow {
  font-weight: bold;
  line-height: 1;
}

/* Dots Indicator */
.carousel-dots {
  display: flex;
  justify-content: center;
  gap: 15px;
  margin-top: 40px;
}

.dot {
  width: 12px;
  height: 12px;
  border-radius: 50%;
  background-color: #333;
  border: 2px solid #666;
  cursor: pointer;
  transition: all 0.3s ease;
  padding: 0;
}

.dot:hover {
  background-color: #555;
  border-color: #FFD700;
}

.dot.active {
  background-color: #FFD700;
  border-color: #FFD700;
  box-shadow: 0 0 8px rgba(255, 215, 0, 0.6);
}

/* Responsive Design */
@media (max-width: 768px) {
  .member-image-wrapper {
    max-width: 100%;
    height: 350px;
  }

  .member-name {
    font-size: 1.8rem;
  }

  .member-title {
    font-size: 1rem;
  }

  .carousel-btn {
    width: 40px;
    height: 40px;
    font-size: 22px;
  }

  .prev-btn {
    left: 10px;
  }

  .next-btn {
    right: 10px;
  }
}

@media (max-width: 480px) {
  .member-image-wrapper {
    height: 280px;
  }

  .member-name {
    font-size: 1.5rem;
  }

  .carousel-btn {
    width: 35px;
    height: 35px;
    font-size: 18px;
  }
}
</style>
