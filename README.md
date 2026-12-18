# Miel — Barrio Web Beauty Salon Template (Basic)

Spanish-language fictional beauty salon website designed for Bogotá, Colombia. The prices, hours, neighborhood, salon name and photos are illustrative demo content. Replace them with verified client information and client-owned or properly licensed photos before launch.

## Quick start (VS Code)

1. Extract this ZIP into its own folder.
2. Open the folder in Visual Studio Code (**File > Open Folder**).
3. Open `index.html` using Live Server or another local static server.
4. Edit `js/config.js`, `index.html` and `css/style.css` to customize.

No build tools or frontend dependencies are required. The site is responsive, includes a Spanish page language, semantic headings, a skip link, visible focus styling, labeled forms, descriptive image alt text, live status messages, reduced-motion support and a keyboard-operable mobile menu. Check accessibility again with the client's content and real screen readers before launch.

## Customize the website

- **Business name, page title, metadata, description, services, prices, opening hours and precise address:** edit `index.html`.
- **WhatsApp:** set `whatsappNumber` in `js/config.js` to the complete international number, digits only (e.g. country code 57 followed by the client's 10-digit Colombian mobile number). Do not use a fabricated number on a live website. Empty means demo mode; no message is sent.
- **Email / Instagram / Facebook / TikTok / Google reviews:** fill the matching values in `js/config.js`. The optional links are hidden by default until configured.
- **Google Maps:** update `mapUrl` to the actual listing or valid location link; if you have a Google Maps embed URL, add it to `mapEmbedUrl` (the optional iframe is hidden until configured).
- **Colors and fonts:** edit the custom properties in the theme block near the end of `css/style.css`.
- **Photos:** replace the WebP images under `assets/img/`; update their meaningful alt text in the HTML. Change `assets/favicon.png` to the business icon.
- **Demo text:** update the example pricing and gallery explanation, remove the fictional address placeholder, adjust the booking copy, and set `demo: false` only when all demo content has been replaced.
- **Privacy:** this demo does not store customer booking data. If you add data collection, analytics, online payments or third-party embeds, add the appropriate privacy notices and obtain consent where required.
- **Pre-launch:** test every link, prices in COP, WhatsApp destination, mobile and keyboard navigation, business hours, location, actual review/social links, HTTPS, photo rights and contact information.

## Publishing the static version to GitHub Pages

Create a new repository, upload the extracted contents with `index.html` at the repository root, then enable GitHub Pages from the branch/root in repository Settings > Pages. No files have been pushed or published by Barrio Web's template creator. A static host cannot execute Node.js. The demo photos will continue to display.


## Appointments

Appointments are requested through the WhatsApp button (once configured). The site does not manage availability, collect online payments, or confirm appointments.


## Project structure

- index.html — Spanish public site
- css/style.css — responsive styles, theme variables
- js/config.js — client contact and social settings
- js/app.js — mobile menu, WhatsApp, optional map/reviews, and (where enabled) live gallery refresh
- assets/ — favicon and local optimized WebP images

Photo assets: AI-generated illustrative salon photographs, not pictures of a real business or actual client results. The nine-photo source contact sheet was created with the built-in image generation tool; final cropped WebP photos are included locally.
