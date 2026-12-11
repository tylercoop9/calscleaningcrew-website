# Calloway's Cleaning Crew: starter site

Static HTML/CSS/JS starter built by C6 Group from the client intake questionnaire (12/7/2026).
Open the folder in VS Code and preview `index.html` (the Live Server extension works well).

## Pages
index, services, residential (includes deep cleaning and move-in/move-out), commercial,
post-construction, short-term-rentals, about (owner bios), service-areas, contact (quote), privacy.
careers.html is kept for later but is not linked from the menu or footer.

Header, footer and nav are repeated in every page. If you change one, change them all
(or move to WordPress / a template system for the full build).

## Placeholders to fill (search the code for TODO, CONFIRM, PLACEHOLDER, JOBBER)
- [x] Logo added (images/logo.png). A vector version (SVG) would be sharper; swap it in if the client has one
- [x] Owner bios (about.html)
- [ ] Our Story paragraph (about.html)
- [x] Home hero photo (images/hero.jpg)
- [ ] Service page photos
- [x] Jobber request form embed (contact.html#quote)
- [ ] Jobber Client Hub login URL (top bar + contact)
- [ ] Google review link and reviews embed once Google Business Profile is live (index.html)
- [x] Google Map embed (service-areas.html)
- [ ] Business hours (contact.html)
- [ ] Confirm insurance and bonding before launch (trust bar on index.html)
- [ ] Confirm "What's included" checklists on each service page with the owners
- [ ] Privacy policy, terms of use, cookie consent (before Meta Pixel)
- [ ] GA4, Search Console, favicon, social share image

## Brand
Colors: Lemon Yellow #F5E65B · Deep Greek Blue #234C85 · Warm Cream #FFF9EB · Deep Navy #172C46 · White
Fonts (Google Fonts): Fraunces (headings, retro serif) and Work Sans (body). Swap them in `<head>` and `css/styles.css` once final fonts are picked.
