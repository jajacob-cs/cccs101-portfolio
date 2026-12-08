# CCCS 101 E-Portfolio

**Student:** James Rafael Jacob
**Section:** BSCS 1A
**GitHub repository:** https://github.com/jajacob-cs/cccs101-portfolio
**Live site:** https://jajacob-cs.github.io/cccs101-portfolio/

## Pages
- `index.html`: Home page with featured learning areas
- `about.html`: Profile avatar, program details (`<dl>`), technical skills, and academic goals
- `projects.html`: Curated artifacts across computational thinking (`#computational-thinking`), systems/CLI (`#systems-cli`), and networking/security (`#networking-security`)
- `domains.html`: Applied computing in two non-computing fields, IoT emerging technology benefit-and-risk table, Iriga City flood advisory need, and cited sources
- `reflections.html`: First-person *What? So What? Now What?* reflections on digital citizenship and course growth, plus four commitments
- `contact.html`: Accessible contact form and direct academic links (`mailto:` and GitHub profile)

## Assets & Styling
- `css/style.css`: Single external stylesheet with `:root` design tokens, skip link, `:focus-visible` outlines, `prefers-reduced-motion` support, and `320 px` mobile responsiveness
- `assets/images/profile-avatar.svg`: Illustrated monogram avatar for `about.html`
- `assets/images/flowchart-grade-calculator.svg`: Control-flow diagram for the grade evaluation algorithm
- `assets/images/terminal-scaffolding.png`: Terminal verification screenshot of repository scaffolding and Git commits
- `assets/images/client-server-diagram.svg`: Client-server HTTPS request and GitHub Pages asset delivery diagram

## Quality Assurance & Release (`v1.1`)
- **HTML & CSS Validation:** All 6 HTML pages (`index.html`, `about.html`, `projects.html`, `domains.html`, `reflections.html`, `contact.html`) and `css/style.css` pass the W3C Nu Html Checker and CSS Validation Service with zero errors.
- **Accessibility:** Lighthouse Accessibility audit on the live home page scored **100/100** (WCAG AA contrast, semantic landmarks, skip-to-content links, labeled form controls, and visible keyboard focus indicators).
- **Responsive Design:** Tested across desktop (`1280 px`), mobile (`375 px`), and narrow mobile (`320 px`) viewports with zero horizontal overflow.
- **Peer Review & Release Tag:** Incorporated peer review refinements (including terminal evidence on `projects.html` and plain-language IoT text on `domains.html`) and tagged the final release as `v1.1`.