# CCCS 101 E-Portfolio

**Student:** James Rafael Jacob

**Section:** BSCS 1A

**GitHub repository:** https://github.com/jajacob-cs/cccs101-portfolio

**Live site:** https://jajacob-cs.github.io/cccs101-portfolio/

![Short tour of the CCCS 101 e-portfolio homepage](assets/images/site-tour.gif)

## Pages
- `index.html`: Front-door home page with status badge, "Start Here" routing links, feature cards, and portfolio proof list.
- `about.html`: Square profile photo, program details (`<dl>`), technical skills, tools used, values, "How I Built This Site" process list, and contact callout.
- `projects.html`: Curated artifacts across computational thinking (`#computational-thinking`), systems/CLI (`#systems-cli`), networking/security (`#networking-security`), and web development (`#web-development`). Also features a Tech Stack summary badge and a live-site deployment card.
- `domains.html`: Applied computing in three non-computing fields (Disaster Risk, Agriculture, Public Health), IoT emerging technology table, Iriga City flood advisory need (with SDG alignment & workflow), and cited sources.
- `reflections.html`: First-person *What? So What? Now What?* reflections on digital citizenship, growth, AI ethics, peer review summary, and future plans.
- `contact.html`: Accessible contact form with autocomplete/placeholders, responsive contact cards, and direct academic links.

## Assets & Styling
- `css/style.css`: Single external stylesheet featuring the "Midnight Blue" dark theme, Fira Code monospace font stack, CSS design tokens, justified paragraph text with left-aligned headings, responsive Flexbox/Grid layouts, inline SVG icon styling, custom text selection, custom scrollbar, glowing borders, smooth scrolling, and header/footer UI enhancements.
- `assets/images/profile-photo.jpg`: Professional portrait photo for `about.html`.
- `assets/images/flowchart-grade-calculator.svg`: Control-flow diagram for the grade evaluation algorithm.
- `assets/images/terminal-scaffolding.png`: Terminal verification screenshot of repository scaffolding and Git commits.
- `assets/images/client-server-diagram.svg`: Client-server HTTPS request and GitHub Pages asset delivery diagram.
- `assets/images/site-tour.gif`: Final looping tour of the live homepage.

## Quality Assurance & Release (`v2.4`)
- **HTML & CSS Validation:** All 6 HTML pages and `css/style.css` pass the W3C Nu Html Checker and CSS Validation Service with zero errors.
- **Accessibility:** Lighthouse Accessibility audit on the live home page and contact page scored **100/100** (WCAG AA contrast, semantic landmarks, skip-to-content and skip-to-footer links with explicit ARIA labels, labeled form controls, visible keyboard focus indicators, accessible button names, and screen-reader-only text for icon-only navigation). 
- **SEO:** Lighthouse SEO audit scored **100/100**.
- **Responsive Design:** Tested across desktop (`1280 px`), tablet (`768 px`), mobile (`375 px`), and narrow mobile (`320 px`) viewports with zero horizontal overflow.
- **Peer Review & Release Tag:** Incorporated peer review refinements and tagged the final release as `v2.4`.

## Changelog
- **v1.2** — Initial release; peer review incorporated.
- **v1.3** — Re-themed to a dark monospace palette with inline SVG icons.
- **v1.4** — Added `web-development` artifacts, "How I Built This Site" section, and site-tour GIF.
- **v1.5** — Expanded reflections (AI ethics, peer review), enhanced contact form, added About page values/learning goals.
- **v1.6** — Upgraded header with terminal icon, active tab styling, and status badge.
- **v1.7** — Final theme shift to "Midnight Blue" with Fira Code; converted navigation to icon-only with `sr-only` text; added skip-to-footer links and unified page colors.
- **v1.8** — Applied justified text alignment for symmetrical paragraph layout; added `hyphens: auto` to prevent awkward spacing gaps.
- **v1.9** — Added a Tech Stack summary badge and a Live Site Deployment card to `projects.html`.
- **v2.0** — Forced all page headings (`h1`, `h2`, `h3`) to left-align while maintaining justified body text.
- **v2.1** — Final UI polish: added a custom themed scrollbar, glowing header/footer borders, smooth form transitions, and profile photo tooltips.
- **v2.2** — Updated the `site-tour.gif` to reflect the final visual theme.
- **v2.3** — Accessibility overhaul: added explicit `aria-label` attributes to all navigation and skip links, improved the muted text contrast to `#b0c2d6`, and removed non-standard `tabindex` to achieve a perfect 100/100 Lighthouse Accessibility score.
- **v2.4** — Final accessibility fix: resolved the "Buttons do not have an accessible name" error by updating the contact form submit button structure, verified the complete removal of positive `tabindex` values, and confirmed a perfect 100/100 on Lighthouse Accessibility and SEO.