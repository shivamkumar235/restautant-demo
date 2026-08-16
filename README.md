# Bite & Brew — Restaurant Demo (React, multi-page)

A simple, normal React + Vite project — two real pages (Home and Order),
using React Router. No fancy state libraries, no over-engineering — just
plain `useState`, one small Context for the cart, and CSS.

## File structure

```
bite-and-brew/
├── index.html
├── package.json
├── vite.config.js
└── src/
    ├── main.jsx              # entry point
    ├── App.jsx               # routes: "/" and "/order"
    ├── index.css             # all styling
    ├── data/
    │   └── menu.js           # menu items — edit this to change the menu
    ├── context/
    │   └── CartContext.jsx   # cart state, shared between Navbar + Order page
    ├── components/
    │   ├── Navbar.jsx
    │   ├── Footer.jsx
    │   ├── Hero.jsx
    │   ├── AboutStrip.jsx
    │   ├── MenuGrid.jsx       # category tabs + item grid (order page)
    │   ├── ItemCard.jsx       # one menu item, add/qty buttons
    │   └── CartSummary.jsx    # cart list + WhatsApp checkout (order page)
    └── pages/
        ├── Home.jsx           # landing page: Hero + AboutStrip
        └── Order.jsx          # separate page: MenuGrid + CartSummary
```

## Pages

- **`/`** (Home) — hero, "View Menu" button, about strip
- **`/order`** — the actual ordering page: menu grid on the left, cart +
  WhatsApp checkout on the right (stacks on mobile)

The cart is shared everywhere via `CartContext`, so the item count badge
in the navbar stays correct even after navigating between pages.

## Run it locally

```
npm install
npm run dev
```
Open the printed link (usually `http://localhost:5173`).

## Make it yours

- **WhatsApp number**: `src/components/CartSummary.jsx` → change
  `WHATSAPP_NUMBER`.
- **Menu items**: edit the array in `src/data/menu.js`.
- **Colors/fonts**: CSS variables at the top of `src/index.css`.

## Deploy

`npm run build` → static site in `dist/`, upload to Netlify/Vercel/GitHub Pages.
