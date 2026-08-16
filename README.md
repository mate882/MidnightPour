# Midnight Pour — Interactive Cocktail Bar Experience

A premium, cinematic frontend concept for **Midnight Pour**, a fictional craft cocktail bar in San Angelo, Texas.

The project focuses on immersive visual design, smooth interactions, and scroll-driven motion using **GSAP** and **ScrollTrigger**. It was built as a frontend showcase project to demonstrate how a modern hospitality website can combine strong visual identity with interactive UI.

## Preview

**Midnight Pour** uses a dark, atmospheric visual system built around:

- Deep navy and black backgrounds
- Gold accent colors
- Neon blue and pink highlights
- Editorial typography
- Glassmorphism-inspired UI elements
- Ambient lighting effects
- Smooth scroll-based transitions
- Interactive cocktail cards

The goal is to create the feeling of entering a sophisticated late-night cocktail bar rather than simply browsing a traditional restaurant website.

## Features

### Cinematic Hero Section

- Animated neon-style brand typography
- Atmospheric gradient background
- Animated grid
- Ambient glowing orbs
- Animated liquid-pour SVG
- Neon flicker effects
- Scroll indicator
- Animated CTA buttons
- GSAP entrance animations

### Interactive Cocktail Cards

The signature cocktail section includes interactive cards with:

- 3D flip animation
- Cocktail information
- Pricing
- Recipe details
- Ingredient lists
- Hover elevation
- Dynamic radial glow following the pointer

Each card can be flipped to reveal the corresponding recipe.

### Horizontal Scroll Experience

The cocktail section uses a horizontal scrolling layout controlled by **GSAP ScrollTrigger**.

As the user scrolls vertically:

1. The section becomes pinned.
2. The cocktail cards move horizontally.
3. The animation is synchronized with the user's scroll position.
4. The section releases once the complete collection has been explored.

This creates a more editorial, immersive browsing experience.

### Animated Statistics

The "Our Story" section contains animated numerical counters for:

- Spirits on Shelf
- Signature Cocktails
- Years in Business
- Nights of Live Music

The counters are triggered when the elements enter the viewport.

### Interactive Menu

The menu uses responsive cards with:

- Hover elevation
- Pointer-based radial lighting
- Category labels
- Cocktail, wine, spirit, and food categories
- Responsive grid layouts

### Live Music Timeline

The events section presents upcoming performances through a vertical timeline.

Each event includes:

- Date and time
- Artist
- Genre
- Description
- Availability status
- Event duration

GSAP animations reveal the timeline items as they enter the viewport.

### Responsive Design

The website adapts across:

- Desktop
- Laptop
- Tablet
- Mobile
- Small mobile screens

The layout, typography, navigation, cocktail cards, menu grid, timeline, and footer all have dedicated responsive behavior.

Touch devices also disable desktop-specific cursor behavior.

## Tech Stack

- **HTML5** — semantic page structure
- **CSS3** — responsive layouts, animations, gradients, glassmorphism, typography, and visual effects
- **JavaScript** — interaction logic and DOM manipulation
- **GSAP** — animation engine
- **GSAP ScrollTrigger** — scroll-driven animations and horizontal scrolling
- **GSAP ScrollToPlugin** — scroll control
- **SVG** — custom cocktail illustrations and animated visual elements
- **Google Fonts** — Playfair Display, Josefin Sans, and Dancing Script

## Animation & Interaction System

The project uses GSAP for most of its advanced motion system.

### Scroll Reveals

Elements are animated into view using reusable GSAP reveal logic with:

- Opacity transitions
- Translation
- Scaling
- Staggered animations
- Reversible ScrollTrigger states

### Ambient Motion

The hero section includes continuously animated background elements:

- Floating light orbs
- Neon brightness animation
- Moving background grid
- Animated liquid pour
- Neon flickering

### Mouse Interaction

Menu cards track the pointer position and dynamically update their radial glow position, creating a localized lighting effect.

### Card Interaction

Cocktail cards use CSS 3D transforms to create a front/back flip interaction.

## Design System

The visual language is based around a late-night luxury aesthetic.

### Typography

**Playfair Display**

Used for:

- Headlines
- Cocktail names
- Large numerical statistics
- Editorial typography

**Josefin Sans**

Used for:

- Navigation
- Body text
- Labels
- Metadata
- UI elements

**Dancing Script**

Used for the Midnight Pour brand identity and neon signage.

### Color Direction

The primary palette combines:

- Near-black
- Deep navy
- Muted gold
- Neon blue
- Neon pink
- Neon amber
- Warm cream

This creates a contrast between luxury editorial styling and modern nightlife aesthetics.

## Project Structure

This project is intentionally lightweight and can run as a standalone static website.

```text
midnight-pour/
│
└── index.html
```

All HTML, CSS, and JavaScript are currently contained in a single HTML file for easy deployment and demonstration.

## Running Locally

No build system or package installation is required.

Clone the repository:

```bash
git clone https://github.com/your-username/midnight-pour.git
```

Open the project:

```bash
cd midnight-pour
```

Then open `index.html` in your browser.

Alternatively, use a local development server such as VS Code Live Server.

## CDN Dependencies

The project loads GSAP directly from a CDN:

- GSAP
- ScrollTrigger
- ScrollToPlugin

Google Fonts are also loaded through Google Fonts.

No JavaScript framework or build tool is required.

## Responsive Breakpoints

The layout includes dedicated behavior for:

- `1200px` — wide tablets and smaller laptops
- `900px` — tablets
- `768px` — mobile navigation transition
- `600px` — mobile devices
- `400px` — small mobile devices

The horizontal cocktail experience and typography are adjusted for smaller screens to preserve usability.

## Design Goals

This project was built around several frontend principles:

- **Visual hierarchy** — guide attention through typography, spacing, lighting, and motion.
- **Motion with purpose** — animations reinforce the experience rather than simply decorating the page.
- **Interactive storytelling** — information is progressively revealed through interaction.
- **Responsive composition** — the visual system adapts instead of simply shrinking.
- **Premium presentation** — typography, spacing, contrast, and animation work together to create a consistent brand identity.

## What This Project Demonstrates

This project demonstrates practical experience with:

- Advanced CSS
- Responsive web design
- DOM manipulation
- GSAP animation
- ScrollTrigger
- Scroll-based storytelling
- Horizontal scrolling interfaces
- CSS 3D transforms
- SVG graphics
- Interactive UI components
- Mouse-position-based effects
- Responsive interaction design
- Component-like reusable animation logic
- Performance-conscious animation patterns

## Project Status

**Completed frontend concept**

The project is currently a static frontend experience. Features such as real reservations, authentication, backend APIs, payment processing, and database-driven menus are not implemented.

The business, events, menu items, contact information, and pricing are fictional and are included for demonstration purposes.

## License

This project is intended as a personal frontend portfolio project.

You may use the code as a reference for learning and experimentation, but the branding, visual design, and content are specific to this project.
