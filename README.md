# Vinayak Construction & Renovation — Website

A modern, professional 5-page static website built with pure HTML5, CSS3, and vanilla JavaScript. No frameworks, no build step.

## File Structure

```
/
├── index.html        Home page
├── about.html         About page
├── services.html      Services page
├── projects.html       Projects / portfolio page
├── contact.html        Contact page (with form + Google Map)
├── style.css           All site styling
├── script.js           Shared JS (nav, animations, form, FAQ, filters)
├── vercel.json         Vercel static hosting config
└── assets/
    └── favicon.svg      Site favicon
```

## Tech Stack

- HTML5
- CSS3 (custom, no Tailwind, no frameworks)
- Vanilla JavaScript (zero dependencies)
- Google Fonts (Playfair Display + DM Sans) via CDN
- Unsplash stock photography (placeholder imagery — replace with real project photos when available)

## Brand Palette

| Role       | Color     | Hex       |
|------------|-----------|-----------|
| Primary    | Deep Navy | `#1A2332` |
| Accent     | Brass Gold| `#C8933A` |
| Background | Off-White | `#F8F6F2` |

## Running Locally

No build step required. Just open `index.html` in a browser, or serve the folder with any static server:

```bash
npx serve .
```

## Deploying to GitHub Pages

1. Push this folder to a GitHub repository.
2. Go to repo Settings → Pages.
3. Set source to the `main` branch, root directory.
4. Your site will be live at `https://<username>.github.io/<repo>/`.

## Deploying to Vercel

1. Push this folder to a GitHub repository.
2. Go to [vercel.com/new](https://vercel.com/new) and import the repo.
3. Framework preset: **Other** (no build command needed).
4. Click Deploy — done.

Or via CLI:

```bash
npm i -g vercel
vercel
```

## Customization Notes

- **Logo**: Currently using an inline SVG house-mark logo (no uploaded logo was provided). Swap the `.logo-mark` SVG in each page's nav/footer with an `<img>` tag pointing to `assets/logo.png` if you have a logo file — colors are already matched to a navy/gold palette that most construction logos would complement.
- **Images**: All project/hero images are sourced from Unsplash as placeholders. Replace `src` attributes in `projects.html` and other pages with real project photography for production use.
- **Contact form**: The form in `contact.html` currently simulates submission client-side. Connect it to a backend (Formspree, Netlify Forms, or a custom API endpoint) to receive real submissions — update the `<form>` action and the JS handler in `script.js`.
- **Google Map**: Embedded via a no-API-key query URL pointing to the business address. For production, consider obtaining a Google Maps API key for a fully branded embed.

## Business Information

**Vinayak Construction & Renovation**
2 County Ct Blvd Suite 400, Brampton, ON L6W 4V1
Phone: (647) 864-3108
