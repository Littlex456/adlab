# AdLab Daily

A seven-page responsive publishing website built with plain HTML, CSS and JavaScript.

## Pages
1. `index.html` — Home
2. `articles.html` — searchable and filterable article listing
3. `article.html` — article detail page (content changes using `?slug=...`)
4. `about.html` — About
5. `contact.html` — Contact form demo
6. `privacy.html` — Privacy policy starter template
7. `terms.html` — Terms and conditions starter template

## Run locally
Open `index.html` in a browser, or use VS Code Live Server.

## Advertising placements
Search the HTML files for `data-ad-slot`. Each element is a reserved responsive placement. The `data-ad-networks` attribute documents the networks intended for that slot. These are placeholders only. No ad network scripts or publisher IDs are included.

Desktop placements include leaderboard and article sidebar formats. On mobile, banner placements become shorter responsive slots and the desktop sidebar is hidden. The article in-content slot remains full-width.

## Before publishing
- Replace demo copy and confirm all editorial information.
- Connect the contact form to a real backend or form service. It currently displays a demo confirmation only.
- Replace the privacy policy and terms templates with documents that accurately describe the live website, data collection, consent tools, jurisdiction and actual ad integrations.
- Add a real favicon, social sharing metadata and sitemap.
- Use a real domain and HTTPS.
- Apply to advertising providers through an eligible adult publisher account. Do not insert live ad code until the site and ad units are approved.
- Implement a consent management solution appropriate to your visitors and provider requirements before enabling personalised advertising where required.

## Add network code later
Keep Google AdSense and Adsterra code in their own clearly labelled integration sections. Follow each provider's current instructions for verification and ad unit code. Do not put two network scripts inside the same placeholder unless the providers explicitly instruct you to do so. Do not use auto-refresh, forced redirects, popunders or deceptive placements.
