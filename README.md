# Lang Holdings Landing Page

A modern landing page for Lang Holdings inspired by HYBE Corporation's website, built with Vue 3 and Vite.

## Features

- **Responsive Navigation**: Hover dropdown menus with smooth animations
- **Logo Animation**: White "LANG HOLDINGS" text transforms to gold wolf logo on hover
- **Smooth Animations**: Line-slide animations under hover text
- **Black Background**: Elegant black theme with gold accents (#FFD700)
- **Hero Section**: Fade-in "We Believe in Creation." text
- **Complete Routing**: All subcategory pages with proper navigation

## Navigation Structure

### Company
- Company Info
- Artist
- Business
- Ethical Management

### Investors
- Sustainability Management
- Corporate Governance
- Announcement
- Public Disclosure Info
- Financial Info
- Stock Info
- IR Event Schedule
- IR Data Room

### Newsroom
- Announcement
- Press
- Notice

### Careers
- Apply
- Lang DNA

## Prerequisites

Before running this project, you need to install:

1. **Node.js** (version 16 or higher)
   - Download from: https://nodejs.org/
   - This will also install npm (Node Package Manager)

## Installation & Setup

1. **Install Dependencies**
   ```bash
   npm install
   ```

2. **Start Development Server**
   ```bash
   npm run dev
   ```

3. **Build for Production**
   ```bash
   npm run build
   ```

4. **Preview Production Build**
   ```bash
   npm run preview
   ```

## Project Structure

```
lang-holdings/
├── src/
│   ├── assets/
│   │   └── images/
│   │       └── wolf-logo.png (placeholder)
│   ├── components/
│   │   ├── Navbar.vue
│   │   └── HeroSection.vue
│   ├── views/
│   │   ├── company/
│   │   │   ├── CompanyInfo.vue
│   │   │   ├── Artist.vue
│   │   │   ├── Business.vue
│   │   │   └── EthicalManagement.vue
│   │   ├── investors/
│   │   │   ├── SustainabilityManagement.vue
│   │   │   ├── CorporateGovernance.vue
│   │   │   ├── Announcement.vue
│   │   │   ├── PublicDisclosureInfo.vue
│   │   │   ├── FinancialInfo.vue
│   │   │   ├── StockInfo.vue
│   │   │   ├── IREventSchedule.vue
│   │   │   └── IRDataRoom.vue
│   │   ├── newsroom/
│   │   │   ├── Announcement.vue
│   │   │   ├── Press.vue
│   │   │   └── Notice.vue
│   │   ├── careers/
│   │   │   ├── Apply.vue
│   │   │   └── LangDNA.vue
│   │   └── Home.vue
│   ├── App.vue
│   └── main.js
├── index.html
├── package.json
├── vite.config.js
└── README.md
```

## Key Features Implemented

### Navigation Bar
- Fixed position with transparent background
- Hover effects with gold color transitions
- Smooth dropdown animations
- Logo swap animation (text to wolf logo)
- Line-slide animations under menu items

### Hero Section
- Full viewport height
- Fade-in animation for main text
- Responsive typography
- Black background with gold accents

### Styling
- Times New Roman font family
- Black background (#000)
- Gold accent color (#FFD700)
- Smooth transitions and animations
- Mobile-responsive design

## Customization

### Adding the Wolf Logo
1. Replace `src/assets/images/wolf-logo.png` with your actual wolf logo image
2. Ensure the image is in PNG format with transparent background
3. Recommended size: 40px height, auto width

### Styling Modifications
- Colors can be changed in the CSS variables
- Font families can be updated in the HTML head and CSS
- Animation timings can be adjusted in the transition properties

## Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)

## Development Notes

- The project uses Vue 3 with Composition API
- Vue Router for navigation
- Vite for fast development and building
- All components are properly structured with scoped styles
- Mobile-first responsive design approach

## Next Steps

1. Install Node.js and npm
2. Run `npm install` to install dependencies
3. Run `npm run dev` to start the development server
4. Open your browser to `http://localhost:3000`
5. Add your actual wolf logo image
6. Customize content and styling as needed