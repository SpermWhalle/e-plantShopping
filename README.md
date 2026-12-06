# e-plantShopping

Paradise Nursery is a shopping cart application for an online house plant shop, built with React and Redux Toolkit.

## Features

- Landing page with the company name, a short "About Us" text and a **Get Started** button.
- Navigation bar with links to **Home**, **Plants** and **Cart**, shown on both the product listing and the cart page.
- Plants grouped into five categories (Air Purifying, Aromatic Fragrant, Insect Repellent, Medicinal, Low Maintenance), each with six plants showing a thumbnail, name, description and price.
- **Add to Cart** button on every plant. After a plant is added, its button is disabled and the cart icon count goes up.
- Shopping cart page with a card for each plant: thumbnail, name, unit price, quantity buttons (+ / -), total cost for that plant and a **Delete** button.
- Total cart amount, a **Continue Shopping** button and a **Checkout** button that shows a "Coming Soon" message.

## Tech stack

- React 18 (function components, `useState`)
- Redux Toolkit and React Redux (`createSlice`, `configureStore`, `useSelector`, `useDispatch`)
- Vite

## Run locally

```bash
npm install
npm run dev
```

## Project structure

| File | Purpose |
|---|---|
| `src/App.jsx` | Landing page and switch to the product list |
| `src/AboutUs.jsx` | Company description |
| `src/ProductList.jsx` | Navbar, plant categories and Add to Cart buttons |
| `src/CartItem.jsx` | Shopping cart page |
| `src/CartSlice.jsx` | Redux slice: `addItem`, `removeItem`, `updateQuantity` |
| `src/store.js` | Redux store |
