# V. S. Siddardh | AI & Data Science Portfolio

A modern, interactive portfolio website showcasing machine learning projects, technical expertise, and professional experience. Built with vanilla HTML, CSS, and JavaScript featuring glassmorphic design, smooth animations, and responsive layouts.

## 🌟 Features

### Design & UX
- **Glassmorphic UI**: Modern frosted glass aesthetic with backdrop blur effects
- **Cosmic Color Scheme**: Purple, cyan, and magenta gradients on a dark background
- **Horizon Glow Effects**: Atmospheric visual elements at top and bottom
- **Smooth Animations**: Parallax scrolling, hover effects, and modal transitions
- **Responsive Design**: Optimized for desktop, tablet, and mobile devices
- **Custom Scrollbar**: Styled scrollbar that glows on hover
- **Noise Texture Overlay**: Subtle film-grain effect for visual depth

### Interactions
- **Mouse Parallax**: 2.5D depth effect that responds to cursor movement (disabled on mobile for performance)
- **Project Modal**: Clickable project cards that open detailed views with tech stacks
- **Form Submission**: Contact form with inline validation
- **Keyboard Navigation**: ESC to close modals, smooth scroll behavior

## 📱 Sections

### Hero Section
- Full-screen introduction with name and tagline
- Call-to-action buttons (Resume, Contact)
- Animated hero image with parallax effect

### About
- Professional summary
- Key skills and expertise overview
- Quick personality/approach statement

### Projects
- **ThyroX-AI**: Explainable ML for thyroid cancer recurrence prediction (95.87% accuracy)
- **MESH Logistics Platform**: Last-mile visibility system with anomaly detection
- **Fraud Detection**: Machine learning classification model
- **Smart HVMS**: Hostel visitor management system
- **NLP Tools**: NLTK morphological analyzers and n-gram processing

Each project card includes:
- Title and description
- Technology stack badges
- Interactive modal with expanded details
- Links to live demo and source code (placeholder)

### Experience
Timeline-based showcase of:
- ML/Data Science internships
- Google Android Development internship (EduSkills/AICTE)
- AWS & Cloud Security certifications (Forage)

### Contact
- Inline contact form with "Mad Libs" style input
- Name, project type, and email fields
- Call-to-action button (currently prevents default submission)

### Footer
- Copyright and contact details
- Social links: GitHub, LinkedIn, Instagram/Dribbble

## 🛠️ Technical Stack

### Frontend
- **HTML5**: Semantic structure with proper meta tags
- **CSS3**: 
  - CSS Custom Properties (variables) for theming
  - Flexbox and Grid layouts
  - Backdrop filters (glassmorphism)
  - Radial and linear gradients
  - CSS transitions and animations
  - Media queries for responsiveness
- **Vanilla JavaScript**:
  - Mouse parallax with requestAnimationFrame
  - DOM manipulation and event listeners
  - Modal state management
  - Responsive detection and mobile optimization

### External Dependencies
- **Google Fonts**: Inter typeface (wght: 300, 400, 500, 600, 700)

## 🎨 Design System

### Color Palette
```
Background:
  --bg-base: #0b0d1a (Primary dark background)
  --bg-surface: rgba(11, 13, 26, 0.6) (Semi-transparent overlay)
  --bg-card: rgba(255, 255, 255, 0.03) (Glassmorphic cards)

Accents:
  --purple: #a855f7
  --cyan: #06b6d4
  --magenta: #ec4899

Text:
  --text-primary: #ffffff
  --text-secondary: #94a3b8
  --text-muted: #64748b
```

### Spacing & Sizing
- Container max-width: 1200px
- Section padding: 100px vertical
- Border radius: 12px (md), 24px (lg), 9999px (full)
- Font family: Inter (Sans-serif)

### Effects
- Glow shadows with semi-transparent colors
- Parallax depth with `data-speed` attributes
- Noise texture via SVG filter
- Smooth cubic-bezier transitions (0.4, 0, 0.2, 1)

## 🚀 Getting Started

### Installation
Simply open `index.html` in a modern web browser. No build process or server required.

```bash
# Clone or download the file
# Open in browser
open index.html
```

### Browser Support
- Chrome/Edge: ✅ Full support
- Firefox: ✅ Full support
- Safari: ✅ Full support (some backdrop-filter variations)
- Mobile browsers: ✅ Optimized (parallax disabled for performance)

## 📋 Project Structure

The entire portfolio is a single-file application:
- **HTML**: Semantic markup with data attributes for modal interaction
- **CSS**: Embedded styles (13KB) with design system variables
- **JavaScript**: Embedded script (0.5KB) for parallax and modal logic

## ⚙️ JavaScript Functionality

### Parallax System
```javascript
- Tracks mouse position with event listeners
- Interpolates position smoothly with LERP (Linear Interpolation)
- Updates element transforms with 3D acceleration
- Disables on mobile devices for performance
```

### Modal System
```javascript
- Opens when project cards are clicked
- Extracts data from data attributes
- Dynamically generates tag elements
- Closes via button, backdrop click, or ESC key
```

## 📝 Content Customization

### Update Personal Information
- Edit name in `<title>` tag
- Update contact details in footer
- Modify the form success message in the form's `onsubmit` handler

### Add/Edit Projects
Add new project cards by copying the structure:
```html
<div class="project-card" 
  data-title="Project Name"
  data-desc="Detailed description..."
  data-tech="Tech1, Tech2, Tech3">
  <!-- Card content -->
</div>
```

### Adjust Colors
Edit CSS variables in `:root` section to customize the color scheme.

### Update Experience Timeline
Add timeline items with the standard card structure:
```html
<div class="timeline-item">
  <div class="timeline-dot"></div>
  <div class="glass-panel timeline-card">
    <!-- Content -->
  </div>
</div>
```

## 🔧 Performance Notes

- **Parallax disabled on mobile**: Detected at 768px breakpoint
- **Optimized animations**: Uses `transform` and `opacity` for GPU acceleration
- **Lazy-loaded fonts**: Google Fonts with preconnect for faster loading
- **Minimal JavaScript**: ~500 lines of vanilla JS, no dependencies

## 📞 Contact & Social

- **Email**: siddardhseera@gmail.com
- **Phone**: 9550888208
- **GitHub**: [siddardh-293001](https://github.com/siddardh-293001)
- **LinkedIn**: [Seera Siddardh](https://linkedin.com/in/seera-siddardh-86a629310)

## 📄 License

© 2026 V. S. Siddardh. All rights reserved.

---

**Last Updated**: 2026  
**Status**: Active & Maintained
