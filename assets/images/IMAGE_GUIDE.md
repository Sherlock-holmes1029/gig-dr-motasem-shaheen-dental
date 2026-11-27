# Dr. Motasem Shaheen Dental Clinic (`clinic-master`) — Image Asset Guide

Place your real clinic photography into this `assets/images/` directory using the **exact filenames** listed below before deploying.

Until local photos are placed here, `index.html` automatically falls back to curated, high-resolution Unsplash dental & clinical photography (and a bespoke `MS` slate-charcoal & clinical-teal serif SVG monogram for the clinic logo) so the site renders 100% finished immediately.

## Required Filenames & Recommended Dimensions

| Filename | Where It Appears | Recommended Aspect / Resolution | Notes |
| --- | --- | --- | --- |
| `logo.png` | Sticky header & footer brand mark | Square `1:1` transparent PNG, min `400×400px` | Automatically falls back to the bespoke `MS` (`#1A202C` / `#0D9488`) serif monogram SVG badge if not yet placed. |
| `doctor-portrait.jpg` | Editorial Hero showcase card | Portrait `4:5` or `3:4`, min `1200×1500px` | High-resolution portrait of Dr. Motasem Shaheen or signature dental clinic hero photo. |
| `clinic-interior.jpg` | About & Clinic Standards section | Landscape `4:3` or `16:10`, min `1400×1050px` | Clean, bright interior shot showcasing the Sweifieh / 7th Circle dental suite and modern sterilization standards. |

## Pre-Launch Contact Placeholders (Edit Once in `CLINIC_CONFIG`)

Before publishing live, replace the four placeholder strings in `CLINIC_CONFIG` inside `index.html` (all WhatsApp CTAs, booking builder links, phone links, social buttons, and Google Maps buttons update automatically):

- `CLINIC_CONFIG.whatsapp`: replace `[INSERT_WHATSAPP_9627XXXXXXXX]` with the clinic's WhatsApp digits (e.g., `96279XXXXXXX`).
- `CLINIC_CONFIG.contact.phoneDisplay`: replace `[INSERT_PHONE_DISPLAY]` with the formatted phone number (e.g., `+962 7 9XXX XXXX`).
- `CLINIC_CONFIG.contact.socialUrl`: replace `[INSERT_SOCIAL_URL]` with the verified Instagram / social profile URL.
- `CLINIC_CONFIG.contact.googleMapsUrl`: replace `[INSERT_MAPS_URL]` with the verified Google Maps link.

## Optimization & Deployment Checklist

1. **Compress before uploading:** Export `.jpg` files as progressive JPEG under **350 KB** for fast mobile 4G loading.
2. **Keep filenames exact:** Match lowercase filenames (`logo.png`, `doctor-portrait.jpg`, `clinic-interior.jpg`) for case-sensitive Netlify / Cloudflare Pages servers.
3. **Production SEO Note:** `<meta name="robots" content="noindex, nofollow" />` is active for staging previews. Switch to `index, follow` when launching on the production domain.
4. **Instant zero-build deployment:** Drag and drop the `dr-motasem-shaheen/` folder directly into **Netlify Drop** or connect it to **Cloudflare Pages** with no build command and output directory set to `/`.
