# Restoran — Fine Dining Landing Page

A single-page, dark-themed restaurant website built with HTML, [Tailwind CSS](https://tailwindcss.com/) (via CDN), and vanilla JavaScript.

![Restoran hero section screenshot](img/hero.png)

## Live Demo

Open `index.html` in a browser, or serve the folder with any static file server:

```bash
python3 -m http.server 8000
```

Then visit `http://localhost:8000`.

## Project Structure

```
.
├── index.html     # All page markup, sections, and inline JavaScript
├── style.css       # Custom CSS: navbar, hero glow, animations, scroll-reveal effects
├── img/            # Local image assets (not currently referenced by index.html)
└── README.md
```

## Tech Stack

- **HTML5** — semantic markup
- **Tailwind CSS** (CDN) — utility-first styling and responsive layout, configured inline in `index.html` with a custom theme (`navy` and `amberbrand` color palettes, custom fonts)
- **Custom CSS** (`style.css`) — effects Tailwind utilities don't cover: sticky glass navbar, hero ambient glow, hover/reveal animations, toast notifications
- **Google Fonts** — Inter (body), Plus Jakarta Sans (headings), Pacifico (section kickers)
- **Vanilla JavaScript** — no framework or build step; handles:
  - Sticky navbar background on scroll
  - Mobile hamburger menu toggle
  - Animated stat counters (triggered via `IntersectionObserver`)
  - Interactive Breakfast / Lunch / Dinner menu tabs with dynamically rendered dish cards
  - Reservation form and newsletter form validation with toast notifications (no native `alert()`)
  - Scroll-triggered reveal animations (`IntersectionObserver`, fires once per element)

## Sections

1. **Navbar** — sticky, glassmorphic, with a dropdown ("Pages") and mobile menu
2. **Hero** — headline, call-to-action buttons, floating dish image, rating badge
3. **Feature strip** — Master Chefs / Quality Food / Online Order / 24/7 Service cards
4. **About** — image gallery, animated experience counters
5. **Food Menu** — tabbed Breakfast/Lunch/Dinner dish listings
6. **Reservation** — split image + booking form ("Book a Table")
7. **Team** — chef profile cards with social links
8. **Testimonials** — customer review cards
9. **Footer** — company links, contact info, opening hours, newsletter signup

## Notes

- All content images currently load from Unsplash with a `placehold.co` fallback (via `onerror`); no backend or build process is required.
- Forms (reservation, newsletter) are client-side only — there is no server to receive submissions. Wire up a backend endpoint before using in production.
- Designed mobile-first and responsive across phone, tablet, and desktop breakpoints.
