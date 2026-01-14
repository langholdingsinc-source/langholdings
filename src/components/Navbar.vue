<template>
  <nav class="navbar">
    <div class="navbar-container">
      <!-- Logo -->
      <div class="logo-container">
        <a href="#" class="logo-link" @click="navigateToHome">
          <span class="logo-text" :class="{ 'logo-hidden': showLogo }">LANG HOLDINGS</span>
          <img 
            v-if="showLogo" 
            src="../assets/images/wolf-logo.png" 
            alt="Lang Holdings Wolf Logo" 
            class="wolf-logo"
          />
        </a>
      </div>

      <!-- Navigation Menu -->
      <ul class="nav-menu">
        <li 
          v-for="category in categories" 
          :key="category.name"
          class="nav-item"
          @mouseenter="handleMouseEnter(category.name)"
          @mouseleave="handleMouseLeave"
        >
          <a href="#" class="nav-link">
            {{ category.name }}
            <span class="nav-line"></span>
          </a>
          
          <!-- Dropdown Menu -->
          <ul class="dropdown-menu" v-show="activeDropdown === category.name">
            <li v-for="subcategory in category.subcategories" :key="subcategory.name">
              <a href="#" class="dropdown-link" @click="navigateToPage(subcategory.name)">
                {{ subcategory.name }}
              </a>
            </li>
          </ul>
        </li>
      </ul>
    </div>
  </nav>
</template>

<script>
export default {
  name: 'Navbar',
  emits: ['navigate'],
  data() {
    return {
      showLogo: false,
      activeDropdown: null,
      categories: [
        {
          name: 'COMPANY',
          subcategories: [
              { name: 'Company Info', route: '/company/info' },
              { name: 'Division', route: '/company/division' },
              { name: 'Ethical Management', route: '/company/ethical' }
          ]
        },
        {
          name: 'INVESTORS',
          subcategories: [
            { name: 'Sustainability Management', route: '/investors/sustainability' },
            { name: 'Corporate Governance', route: '/investors/governance' },
            { name: 'Announcement', route: '/investors/announcement' },
            { name: 'Public Disclosure Info', route: '/investors/disclosure' },
            { name: 'Financial Info', route: '/investors/financial' },
            { name: 'Stock Info', route: '/investors/stock' },
            { name: 'IR Event Schedule', route: '/investors/events' },
            { name: 'IR Data Room', route: '/investors/data-room' }
          ]
        },
        {
          name: 'NEWSROOM',
          subcategories: [
            { name: 'Announcement', route: '/newsroom/announcement' },
            { name: 'Press', route: '/newsroom/press' },
            { name: 'Notice', route: '/newsroom/notice' }
          ]
        },
        {
          name: 'CAREERS',
          subcategories: [
            { name: 'Apply', route: '/careers/apply' },
            { name: 'Lang DNA', route: '/careers/dna' }
          ]
        }
      ]
    }
  },
  methods: {
    handleMouseEnter(categoryName) {
      this.activeDropdown = categoryName
      this.showLogo = true
    },
    handleMouseLeave() {
      this.activeDropdown = null
      this.showLogo = false
    },
    navigateToHome() {
      this.$emit('navigate', 'home')
    },
    navigateToPage(pageName) {
      if (pageName === 'Company Info') {
        this.$emit('navigate', 'company-info')
      } else if (pageName === 'Division') {
        this.$emit('navigate', 'division')
      } else if (pageName === 'Ethical Management') {
        this.$emit('navigate', 'ethical-management')
      } else if (pageName === 'Sustainability Management') {
        this.$emit('navigate', 'sustainable-management')
      } else if (pageName === 'Apply') {
        this.$emit('navigate', 'apply')
      } else if (pageName === 'Lang DNA') {
        this.$emit('navigate', 'lang-dna')
      }
    }
  }
}
</script>

<style scoped>
.navbar {
  position: fixed;
  top: 0;
  left: 0;
  right: 0;
  z-index: 1000;
  background-color: transparent;
  padding: 20px 0;
  transition: all 0.3s ease;
}

.navbar-container {
  max-width: 1200px;
  margin: 0 auto;
  display: flex;
  justify-content: center;
  align-items: center;
  padding: 0 20px;
  position: relative;
}

.logo-container {
  position: absolute;
  left: 0;
  top: 50%;
  transform: translateY(-50%);
}

.logo-link {
  text-decoration: none;
  color: #fff;
  display: flex;
  align-items: center;
  transition: all 0.3s ease;
  cursor: pointer;
}

.logo-link:hover {
  color: #FFD700;
}

.logo-text {
  font-family: 'Times New Roman', serif;
  font-size: 20px;
  font-weight: bold;
  letter-spacing: 1px;
  transition: opacity 0.3s ease;
}

.logo-hidden {
  opacity: 0;
}

.wolf-logo {
  position: absolute;
  left: 0;
  top: 50%;
  transform: translateY(-50%);
  height: 45px;
  width: auto;
  opacity: 1;
  transition: all 0.3s ease;
  filter: brightness(1.1);
}

.nav-menu {
  display: flex;
  list-style: none;
  gap: 40px;
  margin: 0;
  padding: 0;
}

.nav-item {
  position: relative;
}

.nav-link {
  color: #fff;
  text-decoration: none;
  font-family: 'Orbitron', monospace;
  font-size: 16px;
  font-weight: 500;
  letter-spacing: 1px;
  padding: 10px 0;
  position: relative;
  transition: color 0.3s ease;
  display: block;
}

.nav-link:hover {
  color: #FFD700;
}

.nav-line {
  position: absolute;
  bottom: 0;
  left: 0;
  width: 0;
  height: 2px;
  background-color: #FFD700;
  transition: width 0.3s ease;
}

.nav-link:hover .nav-line {
  width: 100%;
}

.dropdown-menu {
  position: absolute;
  top: 100%;
  left: 0;
  background-color: #000;
  min-width: 250px;
  list-style: none;
  padding: 20px 0;
  opacity: 0;
  visibility: hidden;
  transform: translateY(-10px);
  transition: all 0.3s ease;
  box-shadow: 0 4px 20px rgba(0, 0, 0, 0.5);
  margin: 0;
}

.nav-item:hover .dropdown-menu {
  opacity: 1;
  visibility: visible;
  transform: translateY(0);
}

.dropdown-link {
  color: #fff;
  text-decoration: none;
  display: block;
  padding: 12px 20px;
  font-family: 'Orbitron', monospace;
  font-size: 14px;
  transition: all 0.3s ease;
  position: relative;
}

.dropdown-link:hover {
  color: #FFD700;
  background-color: rgba(255, 215, 0, 0.1);
}

.dropdown-link::before {
  content: '';
  position: absolute;
  left: 0;
  top: 0;
  bottom: 0;
  width: 0;
  background-color: #FFD700;
  transition: width 0.3s ease;
}

.dropdown-link:hover::before {
  width: 3px;
}

/* Mobile responsiveness */
@media (max-width: 768px) {
  .navbar-container {
    flex-direction: column;
    gap: 20px;
  }
  
  .logo-container {
    position: static;
    transform: none;
  }
  
  .nav-menu {
    flex-direction: column;
    gap: 20px;
  }
}
</style>