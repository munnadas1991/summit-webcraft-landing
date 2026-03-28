# CLAUDE.md

## Project

Summit Webcraft Landing Page -- a standalone ad/campaign landing page promoting Summit Webcraft's Google, Facebook, and Instagram Ads management services. Links back to www.summitwebcraft.com.

## Architecture

Single `index.html` file with embedded CSS and vanilla JS. No build step, no dependencies.

- **Font:** Syne (display) + Space Mono (mono) + Inter (body) via Google Fonts
- **Colours:** Deep dark (#07080F), indigo accent (#6366F1 / #4F46E5), orange accent (#E8920C)
- **Animations:** Scroll reveal (Intersection Observer), code typing, infinite marquee, counter animations
- **Tracking:** GA4 (G-81SWMEV551) with data-cta event tracking on all buttons

## Conventions

- Canadian English spelling throughout (colour, centre, optimise, analyse)
- No em-dashes
- All CTAs link to www.summitwebcraft.com (contact, work pages)
- noindex/nofollow -- ad landing page, not for organic search
- Reduced motion support via prefers-reduced-motion media query

## Deployment

Static HTML -- deploy anywhere:
```bash
npx netlify deploy --prod --dir=.
# or
npx vercel deploy --prod --yes
```

## Related

- Main site: D:/SummitWebcraft (www.summitwebcraft.com)
- Brand assets: D:/SummitWebcraft/public/images/logo-white.svg
