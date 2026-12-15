# Nice Gadgets — Product Catalog

A responsive e-commerce web application for browsing smartphones, tablets, and accessories with light/dark theme switching, category filtering, sorting, pagination, search, shopping cart, and favorites management.

## Links

- **Live Demo:** https://KOliinyk.github.io/phone-catalog/
- **Repository:** https://github.com/KOliinyk/phone-catalog.git

## About the Project

An online gadget storefront built with React, TypeScript, and Vite (`HashRouter`) that provides category pages, product details, favorites and shopping cart management with `localStorage` persistence, theme switching, and bilingual support (`EN` / `UA`).

## Features

- **Theme Switcher:** Instant switching between light and dark color themes with persistent user preference.
- **Home Page:** Auto-playing hero banner slider with manual controls, *Hot Prices* slider sorted by highest discount, category navigation cards, and *Brand New* models slider.
- **Product Catalog (`/phones`, `/tablets`, `/accessories`):** Category-specific product listings with URL-synced sorting (`Newest`, `Alphabetically`, `Cheapest`), items-per-page selector (`4`, `8`, `16`, `all`), pagination, and debounced search.
- **Product Details (`/product/:id`):** Interactive color and storage capacity selectors, image gallery switcher, detailed description, technical specifications, and randomized *You may also like* recommendations.
- **Shopping Cart (`/cart`):** Add/remove items, adjust quantities, automatic total price and item count calculation, checkout confirmation modal, and `localStorage` persistence.
- **Favorites (`/favorites`):** Save and manage favorite products with instant counter updates in the header and `localStorage` persistence.
- **UX & Navigation:** Sticky header with live cart/favorites badges, breadcrumbs navigation, smooth scroll-to-top button, loading states, and custom 404 / empty-state pages.

## Tech Stack

- **Core:** React, TypeScript, React Router (`HashRouter`)
- **State & Persistence:** React Context API, `useReducer`, `localStorage`
- **Styling:** SCSS, CSS custom properties
- **Build & Deployment:** Vite, GitHub Actions, GitHub Pages

## Project Structure

```text
src/
├── components/   # Reusable UI components (Header, Footer, ProductCard, Loader, etc.)
├── context/      # Global state providers (Cart, Favorites, Theme, Language)
├── pages/        # Route-level pages (Home, Phones, Tablets, Accessories, ProductDetails, Cart, Favorites, NotFound)
├── types/        # TypeScript interfaces and types
├── utils/        # Helper functions and localization dictionary
├── App.tsx       # Root component and routing configuration
└── main.tsx      # Application entry point
```

## Getting Started

1. Clone the repository:

```bash
git clone https://github.com/KOliinyk/phone-catalog.git
cd phone-catalog
```

2. Install dependencies:

```bash
npm install
```

3. Run the development server:

```bash
npm run dev
```

4. Build for production:

```bash
npm run build
```