Aurora Studio — Responsive Landing Site.

How to open the site:
1. Unzip into a folder `aurora-studio/`
2. Open `index.html` in your browser.

Techniques used (CSS-only):
- Mobile menu: checkbox hack (input[type=checkbox] + label) to toggle the nav.
- Lightbox gallery: anchor links + :target to show an overlayed image.
- Responsive layout: CSS Grid + Flexbox, mobile-first media queries at 600px and 1024px.
- CSS variables for color/spacing/typography.
- Print rules included under @media print.
- prefers-reduced-motion support included.

Known issues / notes:
- The contact form is non-functional (action="#").
- Lightbox uses :target; focusing/keyboard trap is limited but the overlay is dismissible via the link.

Files included:
- index.html, about.html, contact.html
- css/style.css
- images/