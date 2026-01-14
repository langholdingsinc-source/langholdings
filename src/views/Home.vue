<template>
  <div class="home">
    <HeroSection @navigate="handleNavigate" />
  </div>
</template>

<script>
import HeroSection from '../components/HeroSection.vue'

export default {
  name: 'Home',
  components: {
    HeroSection
  },
  emits: ['navigate'],
  methods: {
    handleNavigate(page) {
      this.$emit('navigate', page)
    }
  }
}
</script>

<style scoped>
.home {
  min-height: 100vh;
  background-color: #000;
}
</style>