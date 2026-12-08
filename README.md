# CCCS 101 Web E-Portfolio — James Rafael Jacob

Personal academic and project portfolio built for **CCCS 101** using semantic HTML5, responsive CSS, and WCAG accessibility best practices.

- **Repository:** https://github.com/jajacob-cs/cccs101-portfolio
- **Live Site:** https://jajacob-cs.github.io/cccs101-portfolio/

## Structure
- `index.html` — Home overview and portfolio highlights
- `about.html` — Biography, academic background, and technical interests
- `projects.html` — Course projects and redrawn SVG algorithm flowcharts
- `domains.html` — Computing domains explored in CCCS 101
- `reflections.html` — Course reflections and engineering takeaways
- `contact.html` — School email, GitHub profile link, and contact form
- `css/style.css` — Design tokens, WCAG focus/skip-link styles, and responsive layouts
- `assets/images/` — Original redrawn SVG flowcharts (`flowchart-grade-calculator.svg`, `flowchart-number-classifier.svg`)

## Accessibility & Responsive Standards
- Semantic HTML5 landmarks (`<header>`, `<nav>`, `<main>`, `<section>`, `<article>`, `<aside>`, `<footer>`)
- Keyboard-accessible skip link (`#main-content`) and high-contrast `:focus-visible` outlines
- Mobile-first responsive layout verified down to `320 px` width without horizontal overflow
- `prefers-reduced-motion` support