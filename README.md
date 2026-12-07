# e-plantShopping

**Paradise Nursery** is a shopping cart application for an online plant shop, built for the e-plantShopping final project.

## Features

- Landing page with a welcome message, company description and a **Get Started** button
- Product listing page with plants grouped into categories, each showing a thumbnail, name, description and price
- **Add to Cart** buttons that disable and change to **Added to Cart** once a plant is in the cart
- Navbar on the listing and cart pages with links to Home, Plants and Cart, and a cart icon showing the total number of items
- Cart page with per-plant subtotal, total cart amount, increase and decrease buttons, a Delete button, Continue Shopping and Checkout buttons

## Tech stack

React 18, Redux Toolkit (cart state in `CartSlice.jsx`), Vite.

## Run it locally

```bash
npm install
npm run preview
```

Then open http://localhost:4173/e-plantShopping/ in your browser.

## Deploy to GitHub Pages

```bash
npm run deploy
```
