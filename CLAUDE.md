# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a static, single-page landing website for **Investment Company of Karabakh (ICK)**, a construction company founded in 2024 that focuses on reconstruction projects in the liberated territories of Azerbaijan. The website is built with vanilla HTML, CSS, and JavaScript with no external dependencies (except Font Awesome CDN for icons).

**Language**: Azerbaijani (az)

**Key Business Focus**:
- Construction projects in liberated territories (Karabakh region)
- Infrastructure development
- Reconstruction services
- Project management
- Technical support

## File Structure

```
/
├── index.html              # Main HTML file - single page with all sections
├── assets/
│   ├── css/
│   │   └── site.css       # All styles (variables, responsive, animations)
│   └── js/
│       └── site.js        # Interactive features (mobile nav, smooth scroll, animations)
├── logo/
│   ├── ick-latest.svg     # Full company logo (used in hero section)
│   └── ick-simple.svg     # Simplified logo (used in nav and favicon)
└── README.md              # Basic project documentation
```

## Development Commands

This is a static website with no build process. To work with it:

**Local Development**:
```bash
# Serve with any static file server, e.g.:
python3 -m http.server 8000
# or
npx serve .
```

**Deployment**: Works on any static hosting platform (Netlify, Vercel, GitHub Pages, or Nginx)

## Architecture & Code Structure

### HTML Structure (index.html)

The page follows a single-page application pattern with semantic HTML5 sections:

1. **Navigation** (`<nav>`) - Fixed header with logo and smooth scroll links
2. **Hero Section** (`#home`) - Full-viewport hero with logo, heading, and CTA button
3. **About Section** (`#about`) - Company info with 3 statistics cards
4. **Services Section** (`#services`) - 6 service cards with Font Awesome icons
5. **Gallery Section** (`#gallery`) - Photo grid with captions (currently using Pexels CDN images)
6. **Partners Section** (`#partners`) - Partner logos as placeholder initials
7. **Contact Section** (`#contact`) - Contact info with embedded Google Maps
8. **Footer** - Copyright notice

**Icon System**: Service section uses Font Awesome 6.4.0 icons (CDN). When editing services, use Font Awesome class names (e.g., `fa-building`, `fa-road`, `fa-city`).

### CSS Architecture (assets/css/site.css)

**Structure**:
- Global reset and base styles
- Component-specific styles (navigation, hero, sections, cards, forms)
- Responsive breakpoints using media queries
- CSS animations for scroll-triggered effects

**Color Scheme**:
- Primary blue: `#2c5f8d` (corporate blue)
- Hero gradient: `linear-gradient(135deg, #1e3c72 0%, #2c5f8d 50%, #6fa3d9 100%)`
- Contact gradient: `linear-gradient(135deg, #1e3c72 0%, #2c5f8d 100%)`
- Light backgrounds (`#f8f9fa`) for About and Gallery sections
- White cards with hover effects and shadows

**Responsive Breakpoints**:
- Mobile: `max-width: 768px`
- Desktop: Default (1200px max-width container)

### JavaScript Features (assets/js/site.js)

**Core functionality**:
1. **Mobile menu toggle** - Hamburger menu for responsive nav
2. **Smooth scrolling** - Anchor link smooth scroll with navbar auto-close
3. **Navbar scroll effect** - Add `.scrolled` class after 100px scroll
4. **Form submission** - Basic alert message (no backend integration)
5. **Intersection Observer** - Fade-in animations for cards/items on scroll

**Animation Pattern**: Elements start with `opacity: 0` and `translateY(30px)`, then animate to visible when entering viewport.

## Key Technical Details

### Current External Resources
**Gallery Images**: Uses Pexels CDN (lines 136-160 in index.html). Each `<figure>` contains:
- Image with alt text in Azerbaijani
- Caption overlaying bottom of image
- `loading="lazy"` for performance

**Google Maps**: Embedded iframe showing Fuzuli, Azerbaijan location (lines 222-230)

### Contact Information
- **Address**: AZ1900, Füzuli rayonu, Füzuli şəhəri, Heydər Əliyev prospekti, ev 14, mənzil 1
- **Phone**: +995 559 006 503
- **Email**: poladova.leman14@gmail.com

### Contact Section
The contact section displays:
- Address, phone, and email information with Font Awesome icons
- Embedded Google Maps iframe
- No contact form currently implemented

### Logo Integration
Logos are fully integrated:
- **Navigation** (line 14-20): `ick-simple.svg` with text "INVESTMENT COMPANY OF KARABAKH"
- **Hero** (line 39): `ick-latest.svg` as large centered logo
- **Favicon** (line 7): `ick-simple.svg` referenced in `<head>`

## Content Editing Guidelines

### Azerbaijani Language
All content is in Azerbaijani. When editing text:
- Maintain formal business tone
- Use appropriate diacritical marks (ə, ı, ş, ç, etc.)
- Section titles use title case

### Adding/Editing Services
Service cards (lines 83-125) have this structure:
```html
<div class="service-card">
  <div class="service-icon">
    <i class="fas fa-icon-name"></i>
  </div>
  <h3>Service Title</h3>
  <p>Service description</p>
</div>
```

Current services use Font Awesome icons: `fa-building`, `fa-road`, `fa-city`, `fa-tasks`, `fa-tools`, `fa-lightbulb`.
When adding services, browse Font Awesome's free icon set and use appropriate `fas` class names.

### Partners Section
Currently uses placeholder logos with initials. To add real partner logos:
- Replace `.partner-logo` div content with `<img>` tags
- Maintain aspect ratio and sizing in CSS

## Git Workflow

**Main branch**: `main`

The project has transitioned from inline SVG icons to Font Awesome for better maintainability.

## Browser Support

The site uses modern JavaScript features:
- `IntersectionObserver` - No IE11 support
- CSS `backdrop-filter` - Limited Safari support
- Arrow functions and `const`/`let`

For broader support, consider:
- IntersectionObserver polyfill for older browsers
- Autoprefixer for CSS vendor prefixes

## Performance Considerations

- Font Awesome 6.4.0 loaded from CDN - icons used: `fa-building`, `fa-road`, `fa-city`, `fa-tasks`, `fa-tools`, `fa-lightbulb`, `fa-map-marker-alt`, `fa-phone`, `fa-envelope`
- Pexels images: 1200x800px with compression, all use `loading="lazy"` attribute
- Google Maps iframe uses `loading="lazy"`
- No CSS/JS minification
- Consider subsetting Font Awesome to only include used icons for smaller bundle size

## SEO & Meta Tags

Currently minimal. Consider adding:
- Structured data (JSON-LD) for construction company
- More descriptive meta tags
- Open Graph tags for social sharing
- Sitemap (single page, but good practice)

## Future Enhancements

1. Replace placeholder partner logos with real company logos
2. Replace Pexels gallery images with actual project photos
3. Add contact form with backend integration (FormSpree, Netlify Forms, or custom)
4. Consider WebP format for better image performance
5. Add loading animations/skeleton screens
6. Subset Font Awesome to reduce bundle size
7. Add structured data (JSON-LD) for SEO
8. Add more comprehensive meta tags and Open Graph tags
