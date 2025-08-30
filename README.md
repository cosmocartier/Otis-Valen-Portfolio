# Otis Valen Portfolio Website

A modern, interactive portfolio website built with vanilla JavaScript, GSAP animations, and Vite. This is a multi-page portfolio showcasing creative work with smooth animations and engaging user interactions.

## 🎨 Overview

This portfolio website features:
- **Interactive Navigation**: Animated hamburger menu with smooth transitions
- **Dynamic Hero Section**: Rotating background images with scroll-triggered animations
- **Featured Work Showcase**: Interactive portfolio items with hover effects
- **Services Section**: Four main service offerings with visual cards
- **Page Transitions**: Smooth overlay transitions between pages
- **Responsive Design**: Modern, clean aesthetic with custom typography

## 🛠️ Technology Stack

- **Frontend**: Vanilla JavaScript (ES6+ modules)
- **Build Tool**: [Vite](https://vitejs.dev/) - Fast development and optimized builds
- **Animation Library**: [GSAP](https://greensock.com/gsap/) - Professional-grade animations
- **Smooth Scrolling**: [Lenis](https://github.com/studio-freight/lenis) - Buttery-smooth scroll behavior
- **Styling**: Custom CSS with CSS variables for theming
- **Typography**: Custom fonts (Rader, Formula Narrow, Supply Mono)

## 📁 Project Structure

```
otis-valen/
├── index.html              # Home page
├── work.html               # Portfolio showcase
├── about.html              # About page
├── contact.html            # Contact page
├── project.html            # Individual project page
├── package.json            # Dependencies and scripts
├── vite.config.js          # Vite configuration
├── vercel.json             # Vercel deployment config
├── css/                    # Stylesheets
│   ├── globals.css         # Global styles and variables
│   ├── fonts.css           # Typography styles
│   ├── transition.css      # Page transition animations
│   ├── menu.css            # Navigation menu styles
│   ├── home.css            # Home page styles
│   ├── work.css            # Work page styles
│   ├── project.css         # Project page styles
│   ├── about.css           # About page styles
│   ├── contact.css         # Contact page styles
│   └── footer.css          # Footer styles
├── js/                     # JavaScript modules
│   ├── transition.js       # Page transition logic
│   ├── lenis-scroll.js     # Smooth scrolling setup
│   ├── menu.js             # Navigation menu functionality
│   ├── hero.js             # Hero section animations
│   ├── featured-work.js    # Featured work interactions
│   ├── services.js         # Services section animations
│   ├── work.js             # Work page functionality
│   ├── project.js          # Project page functionality
│   ├── about.js            # About page functionality
│   ├── contact.js          # Contact page functionality
│   └── footer.js           # Footer interactions
└── images/                 # Image assets
    ├── global/             # Global images (icons, symbols)
    ├── hero/               # Hero section images
    ├── work-items/         # Portfolio work images
    ├── services/           # Services section images
    └── services-header/    # Services header images
```

## 🚀 Getting Started

### Prerequisites

- **Node.js** (version 16 or higher)
- **npm** (comes with Node.js)

### Installation

1. **Clone or download the project**
   ```bash
   # If using git
   git clone <repository-url>
   cd otis-valen
   
   # Or simply navigate to the project directory
   cd "path/to/otis-valen"
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Start development server**
   ```bash
   npm run dev
   ```

4. **Open your browser**
   Navigate to `http://localhost:5173` (or the URL shown in your terminal)

### Available Scripts

- `npm run dev` - Start development server with hot reload
- `npm run build` - Build for production
- `npm run preview` - Preview production build locally
- `npm run host` - Start development server with network access

## 🎯 Features Explained

### Navigation System
- **Hamburger Menu**: Animated toggle button that reveals full-screen navigation
- **Smooth Transitions**: GSAP-powered animations for menu open/close
- **Page Routing**: Multi-page application with clean URLs

### Hero Section
- **Dynamic Images**: Automatically rotating background images (10 images, 250ms intervals)
- **Scroll Animations**: Parallax effects triggered by scroll position
- **Transform Effects**: Scale, rotation, and position changes based on scroll progress

### Portfolio Showcase
- **Featured Work**: Interactive grid of portfolio items
- **Hover Effects**: Smooth transitions on portfolio item interactions
- **Image Galleries**: Dynamic image loading and display

### Services Section
- **Service Cards**: Four main service offerings with visual representations
- **Interactive Elements**: Hover states and click interactions
- **Visual Hierarchy**: Clear typography and layout structure

### Page Transitions
- **Overlay System**: Multi-layer transition overlays
- **Smooth Animations**: Coordinated entrance and exit animations
- **Loading States**: Visual feedback during page transitions

## 🎨 Customization

### Colors and Theming
The color scheme is defined in `css/globals.css` using CSS variables:

```css
:root {
  --bg: #edf1e8;        /* Background color */
  --bg2: #d7dbd2;       /* Secondary background */
  --fg: #141414;        /* Foreground/text color */
  --accent1: #ed6a5a;   /* Primary accent */
  --accent2: #f4f1bb;   /* Secondary accent */
  --accent3: #9bc1bc;   /* Tertiary accent */
  --accent4: #5d576b;   /* Quaternary accent */
}
```

### Typography
The website uses three custom font families:
- **Rader**: Used for headings (h1, h2, h3)
- **Formula Narrow**: Used for body text and paragraphs
- **Supply Mono**: Used for monospace elements and navigation

### Content Updates
- **Portfolio Items**: Update images in `images/work-items/` and modify HTML structure
- **Services**: Edit service cards in the HTML and update corresponding images
- **Contact Information**: Update email and social links in the navigation and footer

## 🚀 Deployment

### Vercel Deployment (Recommended)

1. **Install Vercel CLI**
   ```bash
   npm install -g vercel
   ```

2. **Build the project**
   ```bash
   npm run build
   ```

3. **Deploy to Vercel**
   ```bash
   vercel
   ```

4. **Follow the prompts** to connect your project and deploy

### Manual Server Deployment

1. **Build for production**
   ```bash
   npm run build
   ```

2. **Upload files** to your web server:
   - Upload the entire `dist/` folder contents
   - Ensure your server supports static file serving

3. **Configure server** (example for Apache):
   ```apache
   # .htaccess file
   RewriteEngine On
   RewriteCond %{REQUEST_FILENAME} !-f
   RewriteCond %{REQUEST_FILENAME} !-d
   RewriteRule ^(.*)$ /index.html [L]
   ```

4. **Configure server** (example for Nginx):
   ```nginx
   location / {
       try_files $uri $uri/ /index.html;
   }
   ```

### Environment Variables
No environment variables are required for this static website.

## 📱 Browser Support

- **Modern Browsers**: Chrome 90+, Firefox 88+, Safari 14+, Edge 90+
- **Mobile**: iOS Safari 14+, Chrome Mobile 90+
- **Features**: ES6 modules, CSS Grid, Flexbox, CSS Variables

## 🔧 Troubleshooting

### Common Issues

1. **Images not loading**
   - Ensure all image paths are correct
   - Check that images exist in the specified directories

2. **Animations not working**
   - Verify GSAP is properly imported
   - Check browser console for JavaScript errors

3. **Build errors**
   - Clear `node_modules` and reinstall: `rm -rf node_modules && npm install`
   - Update Node.js to a compatible version

4. **Deployment issues**
   - Ensure all files are uploaded to the server
   - Check server configuration for static file serving
   - Verify URL rewriting is properly configured

### Performance Optimization

- **Image Optimization**: Compress images before adding to the project
- **Code Splitting**: The modular JavaScript structure already provides good code organization
- **Caching**: Configure appropriate cache headers on your server

## 📄 License

This project is part of the Codegrid template collection. Please refer to the original license terms.

## 🤝 Contributing

This is a template project, but if you find bugs or have suggestions:
1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Submit a pull request

## 📞 Support

For support or questions:
- Check the troubleshooting section above
- Review the Codegrid documentation
- Contact the original template creator

---

**Built with ❤️ by [Codegrid](https://www.youtube.com/@codegrid)**
