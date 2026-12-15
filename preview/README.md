# Calloway's Cleaning Crew: starter site

Static HTML/CSS/JS starter built by C6 Group from the client intake questionnaire (12/7/2026).
Open the folder in VS Code and preview `index.html` (the Live Server extension works well).

## Pages
index, residential (includes deep cleaning and move-in/move-out), commercial, post-construction,
short-term-rentals, event-cleaning, add-on-services, about (story, photo, bios), careers (Join Our Team),
privacy, terms, service-areas, contact (Jobber quote form).
The policy pages are generated from the client's Word documents (effective December 14, 2026).

Header, footer and nav are repeated in every page. If you change one, change them all
(or move to WordPress / a template system for the full build).

## Placeholders to fill (search the code for TODO, CONFIRM, PLACEHOLDER, JOBBER)
- [x] Logo added (images/logo.png). A vector version (SVG) would be sharper; swap it in if the client has one
- [x] Owner bios (about.html)
- [x] Our Story (about.html) and tagline
- [x] Home hero photo (images/hero.jpg)
- [ ] Service page photos
- [x] Jobber request form embed (contact.html#quote)
- [ ] Jobber Client Hub login URL (top bar + contact)
- [x] Google review link (index.html)
- [ ] Show real Google reviews once they come in
- [x] Google Map embed (service-areas.html)
- [x] Business hours (contact.html, footer)
- [x] Insurance and bonding confirmed
- [ ] Confirm "What's included" checklists on each service page with the owners
- [x] Privacy policy and terms & conditions (client-supplied)
- [ ] Cookie consent (before Meta Pixel); privacy policy names Google Analytics/Ads only
- [ ] Service page content for all six services (client sending separately)
- [ ] Employment application form (careers.html)
- [ ] GA4, Search Console, favicon, social share image

## Brand
Colors: Lemon Yellow #F5E65B · Deep Greek Blue #234C85 · Warm Cream #FFF9EB · Deep Navy #172C46 · White
Fonts (Google Fonts): Fraunces (headings, retro serif) and Work Sans (body). Swap them in `<head>` and `css/styles.css` once final fonts are picked.
