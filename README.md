# 🎬 Netflix Clone

A fully responsive Netflix landing page clone built using **HTML5** and **CSS3**, with a small amount of vanilla **JavaScript** used only for the navbar scroll effect.

> Built as part of an academic assignment / placement cell submission.

---

## 📌 Overview

This project replicates the front-end design and layout of Netflix's landing page — including the hero section, scrollable movie carousels, an FAQ accordion, and a multi-column footer — using semantic HTML and modern CSS (Flexbox, Grid, custom properties, transitions).

---

## 🚀 Features

- **Responsive Navbar** — Transparent gradient over the hero section, switches to a solid dark background with shadow once the user scrolls past 50px
- **Hero Section** — Full-width background image with a dark gradient overlay, headline, subheading, and an animated floating-label email sign-up form
- **Movie Row Carousels** — Horizontally scrollable rows (e.g. "Trending Now") with movie poster cards that scale up and reveal a play/add overlay on hover
- **FAQ Accordion** — Built using native HTML `<details>` / `<summary>` elements — expands/collapses with no JavaScript, includes a rotating "+" icon
- **Second Email Signup Section** — Repeated CTA near the bottom of the page, matching the hero form
- **Footer** — 4-column link layout, language selector, support phone number, and copyright text
- **Custom Scrollbar Hiding** — Movie carousels hide the default scrollbar for a cleaner look
- **Fully Responsive** — Adapts across desktop, tablet, and mobile using CSS media queries at 950px, 768px, and 480px breakpoints

---

## 🛠️ Built With

- **HTML5** — Semantic markup (`<header>`, `<main>`, `<section>`, `<footer>`)
- **CSS3** — CSS variables, Flexbox, Grid, `scroll-snap`, transitions, media queries
- **JavaScript (minimal)** — Only used to toggle the `.scrolled` class on the navbar based on scroll position
- **Google Fonts** — `Inter` (UI text) and `Bebas Neue` (logo/headings, to mimic Netflix's typography)
- **Picsum Photos API** — Used for placeholder movie poster and background images

---

## 📁 Project Structure

```
netflix-clone/
│
├── index.html          # Main HTML file (all sections)
├── style.css            # All styling and media queries
└── README.md            # Project documentation
```

> Note: This version uses external placeholder images (`picsum.photos`), so no local `/images` folder is required to run it.

---

## ▶️ How to Run

1. Download or clone this project folder
2. Open the folder in a code editor (e.g. VS Code)
3. Open `index.html` directly in a browser, **or**
4. Use the **Live Server** extension in VS Code for auto-reload on save:
   - Install "Live Server" from the Extensions marketplace
   - Right-click `index.html` → **Open with Live Server**

No installations, build tools, or dependencies are required — it's pure front-end code. An internet connection is needed for the Google Fonts and placeholder images to load correctly.

---

## 📱 Responsiveness

Layout adjusts at the following breakpoints defined in `style.css`:

| Breakpoint | Width         | Key Changes                                              |
|------------|---------------|-----------------------------------------------------------|
| Desktop    | > 950px       | 5 movie cards per row, full-size hero/FAQ text            |
| Tablet     | ≤ 950px       | Email form stacks vertically, hero/FAQ text scales down   |
| Mobile     | ≤ 768px       | 3 movie cards per row, 2-column footer, smaller FAQ text  |
| Small Mobile | ≤ 480px     | 2 movie cards per row, single-column footer, smaller logo |

---

## 🎯 Learning Outcomes

- Structuring a multi-section page with semantic HTML5
- Building responsive layouts using Flexbox and CSS Grid
- Creating a JS-free accordion using `<details>`/`<summary>`
- Implementing hover-based micro-interactions (card scaling, overlay reveal, icon rotation)
- Using CSS custom properties (`:root` variables) for a consistent design system
- Minimal, targeted use of JavaScript only where CSS alone couldn't achieve the effect (scroll detection)

---

## ⚠️ Disclaimer

This project was built **for educational purposes only** as part of a college assignment. It is a front-end design/layout clone and is **not affiliated with, endorsed by, or connected to Netflix, Inc.** in any way. All Netflix trademarks, branding, and content belong to their respective owners. Movie titles and poster images used are placeholders and not real Netflix content.

---

## 👤 Author

**[Your Name]**
[Your College Name]
[Your Email / LinkedIn / GitHub — optional]
