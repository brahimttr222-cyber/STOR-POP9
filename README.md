# CHRONOS – Premium Accessory Store

A single-page e-commerce store for **watches, glasses, and accessories** with a masculine, professional design and animated background.

## Features

- **Animated background** – Stylish gradient shapes and grid
- **Dedicated sections** – Watches, Sunglasses & Eyewear, Other Accessories
- **Discounts** – Section with sale items and badges
- **Seasonal offers** – Winter collection and seasonal products
- **Contact manager** – WhatsApp, Instagram, and Email links
- **Free shipping** – Highlighted in top bar and cart
- **Reviews** – Customer reviews with **4.9** average rating
- **Quick links** – Jump to Watches, Glasses, Accessories, Discounts, Seasonal, Reviews
- **Store details** – Address, hours, contact
- **Shopping cart** – Add/remove items, quantity, total; persists in `localStorage`
- **Responsive** – Mobile-friendly layout and cart drawer

## Tech

- HTML5, CSS3, vanilla JavaScript
- No build step; works as static files
- Fonts: [Google Fonts](https://fonts.google.com/) (Bebas Neue, Outfit)  
- Icons: [Font Awesome](https://fontawesome.com/) (CDN)

## Run locally

1. Clone or download the repo.
2. Open `index.html` in a browser, or serve the folder:
   - **Python:** `python -m http.server 8000` then visit `http://localhost:8000`
   - **Node:** `npx serve` then use the URL shown

## Deploy to GitHub Pages

1. Create a new repository on GitHub.
2. Push this folder (including `index.html`, `css/`, `js/`, `README.md`).
3. In the repo: **Settings → Pages → Source**: choose **main** (or your default branch) and **/ (root)**.
4. Save; your site will be at `https://<username>.github.io/<repo-name>/`.

## Customize

- **Contact links** – In `index.html`, replace:
  - `https://wa.me/1234567890` with your WhatsApp number (e.g. `https://wa.me/33123456789`)
  - `https://instagram.com/chronos_store` with your Instagram
  - `manager@chronos-store.com` with your email
- **Store address & hours** – Edit the “Store Details & Contact” section in `index.html`.
- **Colors & fonts** – Edit CSS variables in `css/styles.css` (`:root`).

## License

Use and modify freely for your store.
