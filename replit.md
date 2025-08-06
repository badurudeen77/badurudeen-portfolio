# Personal Portfolio Website

## Overview

This is a static personal portfolio website for Syed Mohamed Yousuf Badurudheen, a frontend developer. The site serves as a professional showcase featuring sections for home, about, education, skills, projects, and contact information. Built with vanilla HTML, CSS, and JavaScript, it emphasizes clean design, responsive layout, and smooth user interactions.

## User Preferences

Preferred communication style: Simple, everyday language.

## System Architecture

### Frontend Architecture
- **Static Site Architecture**: Built as a single-page application using vanilla web technologies
- **Component Structure**: Organized into distinct sections (hero, about, education, skills, projects, contact) with corresponding navigation
- **Responsive Design**: Mobile-first approach with hamburger menu navigation for smaller screens
- **CSS Architecture**: 
  - CSS custom properties (variables) for consistent theming and easy maintenance
  - Modular styling approach with section-based organization
  - Gradient-based color scheme with primary/secondary color variations

### Design System
- **Typography**: Inter font family from Google Fonts for modern, readable text
- **Color Scheme**: Purple-blue gradient theme with CSS custom properties for consistency
- **Layout**: Flexbox and CSS Grid for responsive layouts
- **Animation**: CSS transitions and smooth scrolling for enhanced user experience

### JavaScript Functionality
- **Navigation**: Active link highlighting based on scroll position
- **Mobile Menu**: Hamburger menu toggle for mobile devices
- **Smooth Scrolling**: Enhanced navigation with offset calculations for fixed navbar
- **Form Handling**: Contact form with basic JavaScript interaction
- **Skill Animations**: Progress bar animations for skills section

### Performance Considerations
- **Minimal Dependencies**: Only external dependencies are Google Fonts and Font Awesome icons
- **Vanilla JavaScript**: No framework overhead for faster loading
- **Optimized CSS**: Custom properties reduce redundancy and improve maintainability

## External Dependencies

### CDN Resources
- **Google Fonts**: Inter font family for typography
- **Font Awesome**: Version 6.4.0 for iconography throughout the site

### Browser APIs
- **Scroll Events**: For navigation highlighting and smooth scrolling
- **DOM Manipulation**: For mobile menu interactions and form handling
- **CSS Custom Properties**: For dynamic theming and consistent design tokens