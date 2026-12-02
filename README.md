# Alba Investment Partners — Production Website

Static marketing website for **Alba Investment Partners SA** (Geneva, Switzerland).

## Architecture & Tech Stack
- **100% Static Site:** Plain HTML5, CSS3, and vanilla JavaScript. No backend, no database, no server-side runtime, and no build step required.
- **Self-Contained Assets:** All images (WebP), brand logos (PNG), custom typography (`.ttf`), hero video (`.mp4`), and scroll sequences are hosted locally inside this repository — zero external CMS/Zyro image dependencies.
- **Forms:** Embedded client-side via HubSpot (`region: eu1`, `portalId: 139496037`):
  - `data-room.html` — Partners' Room / Data Room Access (`2ada8423-2e98-44a0-a90a-49dae0dd0773`)
  - `aco-newsletter-subscription.html` — ACO Newsletter / Factsheet (`73124424-c05a-4d4a-9f32-7cc692dc21d0`)
  - `alba-angle-subscription.html` — The Alba Angle (`087100fc-2caa-4c4b-a412-184254754234`)
  - `request-methodology.html` — Request Full Methodology (`f4e528e5-95ec-4217-a3f6-fb07b5d72b0b`)

## Directory Structure

```text
/
├── index.html                        # Homepage
├── about.html                        # About Us (Story, Mission, Values, The Alba Edge)
├── investment-approach.html          # Investment Approach & Generating Alpha
├── our-people.html                   # Team & Board directory
├── insights.html                     # Insights (Partners' Room, ACO, The Alba Angle)
├── contact.html                      # Contact & Geneva office map
├── data-room.html                    # Partners' Room / Data Room access request form
├── aco-newsletter-subscription.html  # ACO Newsletter subscription form
├── alba-angle-subscription.html      # The Alba Angle subscription form
├── request-methodology.html          # Full methodology request form
├── privacy-policy.html               # Privacy Policy (revFADP)
├── terms-of-use.html                 # Legal Notice / Terms of Use
├── <member-name>.html                # 8 individual team & board bio pages
├── robots.txt                        # Search engine directives
├── sitemap.xml                       # XML sitemap (https://www.albainvestments.ch/)
├── favicon.ico / favicon-*.png       # Browser & Apple Touch icons
├── og-image.jpg                      # Open Graph / social sharing preview image
├── logos/
│   ├── dark.png                      # Dark navbar & schema logo
│   └── light.png                     # Light navbar & footer logo
└── assets/
    ├── fonts/
    │   └── LinotypeAperto-Roman.ttf  # Primary editorial serif font
    ├── video/
    │   └── hero-background.mp4       # Homepage hero background video
    ├── images/
    │   ├── *.webp                    # Page banners, illustrations & photography
    │   └── team/*.webp               # Optimized portrait photos
    └── sequences/
        ├── cathedral/                # Homepage scroll animation frames
        └── jet-deau/                 # Homepage scroll animation frames
```

## Deployment Instructions (Hosting / Server Handover)
1. **Deploy directly from `main`:** Pull or upload the repository root directly into the web server document root (Apache, Nginx, Cloudflare Pages, Netlify, or S3/CloudFront). Entry point is `index.html`.
2. **HTTPS & Canonical Redirect:**
   - Force HTTPS (`https://www.albainvestments.ch`).
   - 301-redirect `http://albainvestments.ch`, `https://albainvestments.ch`, and `http://www.albainvestments.ch` → `https://www.albainvestments.ch`.
3. **Recommended Caching & Compression Headers:**
   - Enable Gzip / Brotli compression for `.html`, `.xml`, `.txt`, `.ttf`.
   - Set long-lived cache headers (`Cache-Control: public, max-age=31536000, immutable`) for `/assets/` and `/logos/`.
   - Keep `Cache-Control: no-cache` (or short TTL) on `*.html` so content updates appear immediately.
4. **Security Headers (Recommended for Swiss Financial Institutions):**
   - `Strict-Transport-Security: max-age=31536000; includeSubDomains`
   - `X-Content-Type-Options: nosniff`
   - `X-Frame-Options: SAMEORIGIN`
   - `Referrer-Policy: strict-origin-when-cross-origin`
   - If enabling a Content Security Policy (`CSP`), allow `fonts.googleapis.com`, `fonts.gstatic.com`, `js-eu1.hsforms.net`, `forms-eu1.hsforms.com`, `forms-eu1.hubspot.com`, and `maps.google.com` (for the contact map embed).
