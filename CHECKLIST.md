# Marsden Auto Centre build checklist

- [x] Single-page primary experience with anchor navigation
- [x] Dedicated service pages
- [x] Mobile-first layout and responsive images
- [x] Opening animation with reduced-motion-safe CSS
- [x] Logo, service, supporting and hero imagery imported from the live Marsden Auto Centre website
- [x] No contact, booking or feedback forms; click-to-call and click-to-email buttons used
- [x] Ten GEO FAQ questions in answer-first sections
- [x] FAQPage, business and Service schema included where applicable
- [x] robots.txt allows GPTBot, OAI-SearchBot, ChatGPT-User, ClaudeBot, PerplexityBot, Google-Extended, Bingbot and Applebot-Extended
- [x] llms.txt and sitemap.xml included
- [x] Lazy-loaded responsive Google map
- [x] Terms and privacy pages
- [x] Social links and full NAP
- [x] No emoji icons; inline SVG menu icon
- [ ] Exact Google Place ID and direct write-review URL: limited pending verified profile access
- [ ] Opening hours: not listed on the source website; contact the business for availability
- [x] Current business logo and website imagery imported from https://www.marsdenautocentre.co.nz/
- [ ] Final FAQ, insurance, WOF, warranty and equipment sign-off: pending Conrad

## Deployment

- [x] GitHub repository created and pushed: https://github.com/scaledsolutionsnz-sketch/marsden-auto-centre-demo
- [x] Production deployment: https://marsden-auto-centre-demo.vercel.app
- [x] Live HTTP smoke checks saved in `verification/live-smoke.json`.
- [x] Live mobile smoke check: 375px, zero forms, zero horizontal overflow and ten FAQ entries.

## Verified brief

Business: Marsden Auto Centre
Phone: 09 433 0313
Email: admin@marsdenautocentre.co.nz
Address: 470 Marsden Point Road, Ruakākā 0171

Notes: Opening hours, insurer list, courtesy-car terms, exact Google Place ID and Conrad sign-off remain to be confirmed.

## Local verification

At 375px, 768px and desktop widths: no fixed-width overflow; cards use fixed aspect-ratio/object-fit; principal links are native tel/mailto; no forms are present.

## Live-site content refresh — 21 September 2026

Imported the live homepage, about information, process, reasons to choose the workshop, all five service descriptions and offerings, and four published customer testimonials. Added about and contact pages; retained existing service routes and added matching live-site aliases. Downloaded 45 source image assets. Replaced placeholder reviews and removed the stale Google rating count. Fixed the About anchor, review text contrast and mobile menu.

Validation: all local page, asset and fragment links resolve; desktop homepage and 375px homepage/service page checked in a browser; no page errors reported; mobile navigation opens and closes and the About link navigates correctly; no horizontal overflow.

## Exact visual match — 21 September 2026

Replaced the previous demo layout with the live site HTML, original stylesheets, fonts, images, video, carousel and mobile menu across all eight primary pages. Existing demo service URLs remain available. Removed production analytics from the demo. The contact form retains the source design and opens a populated email draft, as Vercel static hosting does not run the source PHP mail handler.

Verified desktop and 375px mobile rendering against the source, mobile menu opening, no horizontal overflow and no missing referenced page assets. Some unused theme CSS image URLs also return 404 on the original site; these are recorded in verification/exact-match-assets.json.
