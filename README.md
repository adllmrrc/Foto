<div align="center">

<img src="https://raw.githubusercontent.com/adllmrrc/adllmrrc/main/assets/foto.svg" width="100%" alt="M-ARTY FOTO — Luxury real estate & visual photography showcase"/>

# M-ARTY FOTO

**Premium photography portfolio for high-end real estate, architectural, and commercial visual identity — crafted with minimal elegance and precise attention to detail.**

[![Live Demo](https://img.shields.io/badge/🌐_Live_Demo-foto--eight--virid.vercel.app-e5b97b?style=for-the-badge&logo=vercel)](https://foto-eight-virid.vercel.app/)
[![HTML5](https://img.shields.io/badge/HTML5-Semantic-E34F26?style=for-the-badge&logo=html5&logoColor=white)]()
[![CSS3](https://img.shields.io/badge/CSS3-Custom_Properties-1572B6?style=for-the-badge&logo=css3&logoColor=white)]()
[![JavaScript](https://img.shields.io/badge/JavaScript-Vanilla_ES6+-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)]()
[![License](https://img.shields.io/badge/License-MIT-e5b97b?style=for-the-badge)](LICENSE)

</div>

---

## 🎯 Overview

M-ARTY FOTO is a **single-page portfolio website** designed for a luxury real estate and visual photographer. The site embodies the photographer's philosophy: minimal presentation, maximum impact. Every image is given room to breathe; every interaction serves the work.

### Design Philosophy

- **Image-First** — Photography is the hero; UI recedes
- **Editorial Typography** — Playfair Display (headlines) + Lato (body) for magazine feel
- **Restrained Palette** — Black, white, gold (#C6A15B), warm beige
- **Progressive Disclosure** — Smooth scroll reveals, no overwhelming density

---

## ✨ Features

### 🏠 Hero Section
- **Full-screen Impact** — Immersive entry with animated title reveal
- **Dual CTA** — "Demander un projet" (primary) + scroll indicator
- **Responsive Background** — Optimized hero image per viewport

### 🎨 Prestations (Services)
Three signature offerings presented as editorial cards:
1. **Photographie Immobilière Premium** — Biens d'exception, architecture, hôtels particuliers
2. **Visuels Commerciaux & Marques** — Boutiques, hôtels, espaces de prestige
3. **Expériences Immersives 360°** — Visites virtuelles fluides et haut de gamme

### 🖼️ Portfolio Gallery
- **8 Curated Projects** — Responsive grid (4/2/1 columns)
- **Categories** — Immobilier prestige, Hôtellerie, Commerce
- **Lightbox-Ready** — High-res source images in `/Imgs/`
- **Hover Reveal** — Subtle scale + caption on desktop

### 👤 À Propos (About)
- **Photographer Statement** — Minimalist, demanding approach
- **Process** — Brief → Preparation → Shooting → Post-production → Delivery
- **Values** — Precision, atmosphere, standing

### 🤝 Collaborations & Social Proof
- **Client Types** — Agences immobilières premium, Marques & commerces, Projets privés
- **Testimonials** — Two featured quotes with attribution

### 📬 Contact
- **Email Link** — `mailto:contact@martyfoto.fr?subject=Demande de projet`
- **Phone** — `tel:+33689610363`
- **Direct Email** — `artyfoto@gmail.com`

---

## 🖥️ Screenshots

<div align="center">

| Hero | Prestations | Portfolio Grid |
|:---:|:---:|:---:|
| ![Hero](assets/screenshots/foto-desktop-light-home.webp) | ![Services](assets/screenshots/foto-gallery-desktop.png) | ![Portfolio](assets/screenshots/foto-desktop-light-gallery.webp) |

| About | Collaborations | Contact |
|:---:|:---:|:---:|
| ![About](assets/screenshots/foto-desktop-light-about.webp) | ![Collabs](assets/screenshots/foto-about-desktop.png) | ![Contact](assets/screenshots/foto-desktop-light-contact.webp) |

| Mobile Hero | Mobile Nav | Mobile Gallery |
|:---:|:---:|:---:|
| ![Mobile Hero](assets/screenshots/foto-mobile-light-home.webp) | ![Mobile Nav](assets/screenshots/foto-home-mobile.png) | ![Mobile Gallery](assets/screenshots/foto-mobile-light-gallery.webp) |

*Real application screenshots captured from [foto-eight-virid.vercel.app](https://foto-eight-virid.vercel.app/)*

</div>

---

## 🛠️ Tech Stack

| Layer | Technology |
|-------|------------|
| **Structure** | Semantic HTML5 (single `index.html`) |
| **Styling** | Embedded CSS with Custom Properties (no build step) |
| **Typography** | Google Fonts: Playfair Display (headlines) + Lato (body) |
| **Interactions** | Vanilla ES6+ JavaScript (single `<script>`) |
| **Responsive** | Mobile-first CSS Grid + Flexbox, fluid typography (`clamp()`) |
| **Images** | Optimized JPG/WebP in `/Imgs/` (manual optimization) |
| **Deployment** | Vercel (static, zero-config) |
| **Performance** | No JS frameworks, critical CSS inlined, font preconnect |

---

## 📁 Project Structure

```
Foto/
├── index.html          # Complete application (640 lines)
│   # Sections:
│   # - Hero (full-screen, animated)
│   # - Positioning statement
│   # - Prestations (3 service cards)
│   # - Portfolio (8-image responsive grid)
│   # - About (philosophy + process)
│   # - Collaborations (client types + testimonials)
│   # - Contact (email, phone, mailto link)
│   # - Footer (copyright)
├── Imgs/               # Portfolio images (13 files)
│   ├── Paysage 1.jpg   # Immobilier prestige
│   ├── Paysage 2.jpg
│   ├── Paysage 3.jpg
│   ├── Paysage 4.jpg
│   ├── Paysage 5.jpg
│   ├── Paysage 6.jpg
│   ├── image.jpg       # Hôtellerie
│   ├── Portrait1.jpg   # Commerce
│   └── ...             # Additional assets
├── assets/
│   └── screenshots/    # App screenshots for documentation
└── LICENSE             # MIT License
```

---

## 🎨 Design System

### Colors

```css
:root {
  /* Brand */
  --gold: #C6A15B;           /* Primary accent */
  --gold-dark: #A88A42;      /* Hover/active */
  --gold-light: #E8D5B7;     /* Subtle backgrounds */
  
  /* Neutral */
  --black: #000000;
  --white: #FFFFFF;
  --beige: #F5F0E8;          /* Section backgrounds */
  --beige-dark: #E8E0D0;
  
  /* Typography */
  --text-primary: #000000;
  --text-secondary: #333333;
  --text-muted: #666666;
  --text-on-dark: #FFFFFF;
  
  /* Borders */
  --border: #E0D8CC;
  --border-dark: #C6A15B;
}
```

### Typography

```css
:root {
  --font-display: 'Playfair Display', serif;    /* Headlines, quotes */
  --font-body: 'Lato', sans-serif;               /* Body, UI, navigation */
  
  /* Fluid Scale */
  --fs-hero: clamp(2.5rem, 6vw, 5rem);           /* Hero title */
  --fs-h1: clamp(2rem, 4vw, 3.5rem);             /* Section titles */
  --fs-h2: clamp(1.5rem, 3vw, 2.5rem);           /* Subsection titles */
  --fs-body: clamp(1rem, 1.5vw, 1.125rem);       /* Body text */
  --fs-sm: clamp(0.875rem, 1.2vw, 1rem);         /* Captions, meta */
}
```

### Spacing & Layout

```css
:root {
  --space-xs: 0.5rem;
  --space-sm: 1rem;
  --space-md: 2rem;
  --space-lg: 4rem;
  --space-xl: 6rem;
  
  --container-max: 1200px;
  --container-padding: 1.5rem;
  
  --grid-gap: 1.5rem;
  --card-radius: 0;           /* Sharp corners, editorial feel */
  --transition: 0.4s cubic-bezier(0.25, 0.46, 0.45, 0.94);
}
```

---

## 🚀 Quick Start

### Local Development

```bash
# Clone
git clone https://github.com/adllmrrc/Foto.git
cd Foto

# Serve locally (any static server)
npx serve .
# or
python -m http.server 8080
# Open http://localhost:3000 (or shown port)
```

### Image Optimization (Recommended)

```bash
# Install sharp (or use online tools)
npm i -g sharp-cli

# Optimize all images
sharp -i Imgs -o Imgs/optimized --quality 85 --format webp
# Update index.html src references
```

### Deploy to Vercel

```bash
# Install Vercel CLI
npm i -g vercel

# Deploy
vercel --prod
# Zero config needed — static site detected automatically
```

---

## 📱 Responsive Breakpoints

| Breakpoint | Columns | Behavior |
|------------|---------|----------|
| **Desktop (≥1024px)** | 4-col portfolio | Full nav, side-by-side sections |
| **Tablet (768–1023px)** | 2-col portfolio | Stacked services, adjusted gaps |
| **Mobile (<768px)** | 1-col portfolio | Burger menu, full-width cards, touch-optimized |

### Mobile Navigation
- **Hamburger Menu** — CSS-only toggle (`:checked` + sibling selector)
- **Slide-down Panel** — Full-height, backdrop blur, staggered links
- **No JS Required** — Pure CSS interaction

---

## ♿ Accessibility

| Feature | Implementation |
|---------|----------------|
| **Semantic HTML** | `<header>`, `<main>`, `<section>`, `<footer>`, `<nav>` |
| **Alt Text** | All portfolio images have descriptive `alt` |
| **Color Contrast** | Gold on black (7.2:1), beige on black (8.1:1) |
| **Focus States** | Visible outlines on all interactive elements |
| **Language** | `lang="fr"` on `<html>` |
| **Reduced Motion** | `@media (prefers-reduced-motion)` disables animations |

---

## 📄 License

MIT License — see [LICENSE](LICENSE) for details.

---

<div align="center">

**Crafted with intention by [Chahine Dahabi](https://github.com/adllmrrc)**

[🌐 Live Site](https://foto-eight-virid.vercel.app/) · [📦 Repository](https://github.com/adllmrrc/Foto) · [🐛 Issues](https://github.com/adllmrrc/Foto/issues) · [📬 Contact](mailto:Chahine.daha@gmail.com)

</div>