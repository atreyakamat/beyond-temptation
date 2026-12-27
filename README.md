# Beyond Temptation website

Website for Beyond Temptation, a café in Mapusa, Goa.

## What's on it

- **Home:** the brand and what to try.
- **Menu:** items with prices, and ordering on WhatsApp.
- **Events:** enquiries for hosting an event.
- **Gallery:** photos of the café and food.
- **Visit:** where it is and how to get there.

## Stack

Astro 4, React, Tailwind CSS, Framer Motion and Lenis. Netlify builds it to `dist`.

## Run it

```bash
npm install
npm run dev      # http://localhost:4321
npm run build
npm run preview
```

## Changing the content

- `src/data/site.ts`: address, hours, phone and links.
- `src/data/menu.ts`: menu items and prices.

Files in `src/pages` that end in `-new` or `-enhanced` are earlier versions of the same pages.
