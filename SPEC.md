# Futuristic Portfolio Website — SPEC.md

## 1. Concept & Vision

A cyberpunk-inspired developer portfolio that feels like stepping into a high-tech command center. The experience blends dark, moody atmosphere with electric neon accents, holographic UI elements, and dynamic particle systems. Every interaction feels like manipulating advanced technology — precise, responsive, and visually stunning.

## 2. Design Language

### Aesthetic Direction
Cyberpunk command center meets sci-fi terminal — dark backgrounds with glowing neon accents, glassmorphic panels, scan lines, and holographic effects.

### Color Palette
- **Primary Background**: `#0a0a0f` (Deep space black)
- **Secondary Background**: `#12121a` (Dark panel)
- **Primary Accent**: `#00f0ff` (Cyan neon)
- **Secondary Accent**: `#ff00aa` (Magenta neon)
- **Tertiary Accent**: `#7b2dff` (Purple glow)
- **Text Primary**: `#ffffff`
- **Text Secondary**: `#8892b0`
- **Glass**: `rgba(255, 255, 255, 0.05)`

### Typography
- **Headings**: Orbitron (futuristic geometric sans)
- **Body**: Rajdhani (tech-inspired readable)
- **Monospace accent**: JetBrains Mono (for code/terminal elements)

### Spatial System
- Base unit: 8px
- Section padding: 120px vertical
- Container max-width: 1200px
- Card border-radius: 12px with glowing borders

### Motion Philosophy
- **Page load**: Glitch text reveal effect on hero name
- **Scroll**: Parallax particle background, sections fade-slide up
- **Hover**: Neon glow intensification, subtle scale, border pulse
- **Transitions**: 300-500ms cubic-bezier(0.4, 0, 0.2, 1)
- **Ambient**: Floating particles, pulsing glows, scanning lines

### Visual Assets
- Icons: Phosphor Icons (thin weight for cyberpunk feel)
- Background: Animated particle system + grid overlay
- Decorative: Scan lines overlay, corner brackets on panels, hex patterns

## 3. Layout & Structure

### Hero Section (100vh)
- Full-screen with animated particle background
- Centered name with glitch effect
- Typing subtitle (developer role)
- Scroll indicator with pulse animation
- Floating hex grid overlay

### About Section
- Split layout: image with glass frame left, bio text right
- Stats grid (years experience, projects, technologies)
- Animated number counters
- Corner bracket decorations

### Skills Section
- Glass cards arranged in floating grid
- Skill categories with icons
- Progress bars with glow effect
- Hover reveals more detail

### Projects Section
- 3D perspective card carousel effect
- Project cards with:
  - Screenshot/preview with gradient overlay
  - Tech stack tags
  - GitHub/live links with icon buttons
  - Hover: card lifts, border glows

### Contact Section
- Terminal-style interface
- Social links as command buttons
- Animated typing for contact info
- Form with glowing inputs (non-functional, displays terminal response)

### Footer
- Minimal with copyright
- Animated scan line
- Back to top button

## 4. Features & Interactions

### Particle System
- Canvas-based floating particles
- Particles connect with lines when near
- Mouse interaction: particles repel/attract
- Colors from accent palette

### Glitch Text Effect
- Random character substitution
- RGB split effect
- Triggers on load, can be re-triggered

### Scroll Animations
- Intersection Observer for reveal animations
- Staggered element entry
- Parallax depth on background layers

### Navigation
- Fixed top nav with glass effect
- Smooth scroll to sections
- Active section indicator
- Mobile: hamburger menu with slide-in panel

### Custom Cursor
- Glowing dot cursor
- Trail effect
- Changes on interactive elements

## 5. Component Inventory

### NavBar
- States: default (transparent), scrolled (glass bg), mobile-open
- Links with underline animation on hover
- Logo with pulse glow

### HeroTitle
- Glitch effect on mount
- Gradient text fill
- Floating animation

### TypeWriter
- Blinking cursor
- Types out role strings in sequence
- Variable typing speed

### GlassCard
- States: default, hover (glow + lift), active
- Corner brackets decoration
- Inner content slot

### SkillBadge
- Icon + label
- Progress indicator
- Glow on hover

### ProjectCard
- Image thumbnail with overlay
- Title and description
- Tech tags
- Action buttons
- States: default, hover (3D tilt + glow)

### TerminalWindow
- Window controls (dots)
- Command history display
- Animated typing
- Blinking cursor

### Button
- Variants: primary (cyan glow), secondary (outline), ghost
- States: default, hover, active, disabled
- Ripple effect on click

### ScrollIndicator
- Animated chevron
- "Scroll" text
- Pulse animation

## 6. Technical Approach

- **Single HTML file** with embedded CSS and JavaScript
- **No frameworks** — vanilla JS for maximum performance
- **CSS Custom Properties** for theming
- **Canvas API** for particle system
- **Intersection Observer** for scroll animations
- **RequestAnimationFrame** for smooth animations
- **Google Fonts**: Orbitron, Rajdhani, JetBrains Mono
- **External**: Phosphor Icons CDN