<template>
  <div id="app" class="lang-holdings-app">
    <Navbar @navigate="handleNavigation" />
    <Home v-if="currentPage === 'home'" @navigate="handleNavigation" />
    <CompanyInfo v-if="currentPage === 'company-info'" />
    <Division v-if="currentPage === 'division'" />
    <EthicalManagement v-if="currentPage === 'ethical-management'" />
  <SustainableManagement v-if="currentPage === 'sustainable-management'" />
  <CookiePolicy v-if="currentPage === 'cookie-policy'" />
  <PrivacyPolicy v-if="currentPage === 'privacy-policy'" />
  <RelatedLinks v-if="currentPage === 'related-links'" />
  <Apply v-if="currentPage === 'apply'" />
  <LangDNA v-if="currentPage === 'lang-dna'" @navigate="handleNavigation" />
  <Footer v-if="currentPage !== 'home'" @navigate="handleNavigation" />
  </div>
</template>

<script setup>
import { ref } from 'vue'
import Navbar from './components/Navbar.vue'
import Home from './views/Home.vue'
import CompanyInfo from './views/company/CompanyInfo.vue'
import Division from './views/company/Division.vue'
import EthicalManagement from './views/company/EthicalManagement.vue'
import SustainableManagement from './views/investors/SustainableManagement.vue'
import Footer from './components/Footer.vue'
import CookiePolicy from './views/CookiePolicy.vue'
import PrivacyPolicy from './views/PrivacyPolicy.vue'
import RelatedLinks from './views/RelatedLinks.vue'
import Apply from './views/careers/Apply.vue'
import LangDNA from './views/careers/LangDNA.vue'

const currentPage = ref('home')

const handleNavigation = (page) => {
  currentPage.value = page
}
</script>

<style>
body {
  margin: 0;
  font-family: 'Times New Roman', serif;
  background-color: #000;
  color: #fff;
}

#app {
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
}

.lang-holdings-app {
  min-height: 100vh;
  background-color: #000;
  display: flex;
  flex-direction: column;
}
</style>