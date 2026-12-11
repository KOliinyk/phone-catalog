# Nice Gadgets — Product Catalog

A responsive e-commerce web application for browsing smartphones, tablets, and accessories with light/dark theme switching, category filtering, sorting, pagination, search, shopping cart, and favorites management.

## Live Demo

- **[Live Demo](https://KOliinyk.github.io/phone-catalog/)**

## Features

- **Theme Switcher:** Instant switching between light and dark color themes with persistent user preference.
- **Home Page:** Auto-playing hero banner slider with manual controls, *Hot Prices* slider sorted by highest discount, category navigation cards, and *Brand New* models slider.
- **Product Catalog (`/phones`, `/tablets`, `/accessories`):** Category-specific product listings with URL-synced sorting (`Newest`, `Alphabetically`, `Cheapest`), items-per-page selector (`4`, `8`, `16`, `all`), pagination, and debounced search.
- **Product Details (`/product/:productId`):** Interactive color and storage capacity selectors, image gallery switcher, detailed description, technical specifications, and randomized *You may also like* recommendations.
- **Shopping Cart (`/cart`):** Add/remove items, adjust quantities, automatic total price and item count calculation, checkout confirmation modal, and `localStorage` persistence.
- **Favorites (`/favorites`):** Save and manage favorite products with instant counter updates in the header and `localStorage` persistence.
- **UX & Navigation:** Sticky header with live cart/favorites badges, breadcrumbs navigation, smooth scroll-to-top button, loading states, and custom 404 / empty-state pages.

## Tech Stack

- **Core:** React 18, TypeScript, React Router v6
- **Styling:** SCSS (CSS Modules), Bulma, Font Awesome
- **Build & Deployment:** Vite, GitHub Pages

## Getting Started

1. Clone the repository:
   git clone https://github.com/KOliinyk/phone-catalog.git
   cd phone-catalog

2. Install dependencies:
   npm install

3. Run the development server:
   npm start

4. Build for production:
   npm run build