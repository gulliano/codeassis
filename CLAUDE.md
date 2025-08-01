# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a mobile-first fashion e-commerce application called "ClothFits" built as a static web application. The codebase consists of a single-page application with HTML, CSS, and static assets.

## File Structure

- `index.html` - Main application entry point containing the complete UI structure
- `style.css` - All styling using CSS custom properties and modern CSS features
- `mok.png` - Static image asset
- `.gitignore` - Git ignore file (references YoYo AI version control)

## Architecture

The application is built as a **mobile-first responsive web app** designed to mimic a native mobile experience:

### Layout Structure
- **Fixed mobile container**: Max-width 430px centered layout
- **Component hierarchy**: Header → Stories → Promo → Trending → Bottom Navigation
- **Navigation**: Fixed bottom navigation bar with 5 icon-based menu items

### Design System
The app uses a cohesive design system defined in CSS custom properties:
- **Primary color**: `--primary-green: #39FF14` (neon green accent)
- **Color palette**: Dark gray (`#1E1E1E`), medium gray (`#888888`), light gray (`#F5F5F5`), white
- **Typography**: Poppins font family from Google Fonts
- **Border radius**: Two standard sizes (1rem and 2rem)

### Key UI Components
1. **Stories section**: Horizontal scrollable avatar list with gradient borders
2. **Promo card**: Background image with overlay text and countdown timer
3. **Product grid**: Two-column layout with arrow navigation buttons
4. **Bottom navigation**: Fixed floating navigation with active state styling

## Development Approach

Since this is a static HTML/CSS application:
- **No build process** - Files can be opened directly in browser
- **No package manager** - All dependencies loaded via CDN
- **No framework** - Pure HTML/CSS with inline SVG icons
- **Mobile-first design** - Optimized for mobile viewport (max-width: 430px)

## Testing

To test the application:
- Open `index.html` directly in a web browser
- Use browser developer tools to simulate mobile devices
- Test responsive behavior at different screen sizes
- Verify all interactive elements (links, buttons) are functional

## Assets and External Dependencies

- **Google Fonts**: Poppins font family
- **Placeholder images**: Using placeholder.com and pravatar.cc for demo content
- **Icons**: Inline SVG icons throughout the interface