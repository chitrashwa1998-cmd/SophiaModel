# Fashion Model Portfolio Website

## Overview
A complete, responsive fashion model portfolio website built with pure HTML, CSS, and JavaScript. This is a front-end only project with no backend dependencies, frameworks, or libraries.

**Purpose**: Professional portfolio showcase for fashion models featuring galleries, video reel, measurements, experience, and contact information.

**Current State**: Fully functional and running on Python's HTTP server on port 5000.

## Recent Changes
- **November 19, 2025**: Initial project creation and updates
  - Created comprehensive HTML structure with all required sections
  - Implemented responsive CSS with modern animations and hover effects
  - Added vanilla JavaScript for lightbox, mobile menu, smooth scroll, and video modal
  - Set up Python HTTP server workflow for serving static files
  - Updated portfolio images to be category-appropriate (Editorial, Commercial, Runway, Beauty)
  - Replaced video with working sample video URL
  - Updated Polaroids section to use same person (currently using different crops of same image - replace with actual model photos for best results)
  - Fixed JavaScript error in smooth scroll for href="#" anchors

## Project Architecture

### File Structure
```
/
├── index.html       # Main HTML file with all sections
├── style.css        # Complete responsive styling
├── script.js        # Vanilla JavaScript functionality
├── .gitignore       # Git ignore file
└── replit.md        # Project documentation
```

### Technology Stack
- **HTML5**: Semantic markup with accessibility features
- **CSS3**: Modern styling with Grid, Flexbox, animations, and media queries
- **Vanilla JavaScript (ES6+)**: No frameworks or libraries
- **Python HTTP Server**: Simple static file server on port 5000

### Key Sections
1. **Hero Section**: Fullscreen background with model name, tagline, and CTAs
2. **About Me**: Bio, specializations, achievements, resume download
3. **Measurements & Comp Card**: Model statistics in clean card layout
4. **Portfolio**: Multi-category gallery (Editorial, Commercial, Runway, Beauty, Polaroids) with lightbox
5. **Video Reel**: Embedded video with thumbnail and modal overlay
6. **Experience**: Runway shows, brand work, editorial features, agency info
7. **Testimonials**: Client/photographer quotes
8. **Contact**: Display-only contact information (no form)

### Key Features
- Fully responsive design (mobile, tablet, desktop)
- Lightbox modal for image viewing with keyboard navigation
- Mobile-friendly hamburger menu
- Smooth scroll navigation
- Video modal overlay
- Intersection Observer for scroll animations
- Modern UI with hover effects and transitions

## User Preferences
None specified yet.

## Customization Guide
To replace placeholder content:

1. **Images**: Replace Unsplash URLs in `index.html` with actual model photos
2. **Text Content**: Update model name, bio, achievements, and experience in `index.html`
3. **Measurements**: Edit the measurements section with actual stats
4. **Video**: Replace the video source URL in the video element
5. **Contact Info**: Update email, phone, agency details in the contact section
6. **Colors**: Modify CSS variables in `style.css` under `:root` selector
7. **Branding**: Update model name in navbar logo and hero section

## Running the Project
The website runs automatically via the "Start website" workflow using:
```bash
python -m http.server 5000
```

Access the website through the Replit webview panel.
