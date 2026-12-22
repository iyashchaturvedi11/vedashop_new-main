# Veda Structure

Veda Structure is a responsive React and TypeScript storefront for gemstones, Rudraksha, spiritual guides, and custom gemstone jewellery.

Live website: [https://store.vedastructure.com/](https://store.vedastructure.com/)

## Features

- Gemstone and Rudraksha product catalogs
- Zodiac, planet, purpose, and astrology guides
- Search, category filters, wishlist, and recently viewed products
- Shopping cart and checkout flow
- Custom jewellery request builder
- Gemstone recommendation experience
- Certificate and authenticity information
- Admin dashboard interface
- Responsive desktop and mobile navigation

## Technology Stack

- React 18
- TypeScript
- Vite
- React Router
- Tailwind CSS
- Lucide React
- Prisma schema and PostgreSQL configuration

## Prerequisites

- Node.js 18 or newer
- npm

## Installation

1. Open the project directory:

```powershell
cd vedashop_new-main
```

2. Install dependencies:

```powershell
npm install
```

3. Start the development server:

```powershell
npm run dev
```

The Vite development server uses port `3000` by default.

Open `http://localhost:3000` in a browser.

## Available Scripts

| Command | Description |
| --- | --- |
| `npm run dev` | Start the Vite development server |
| `npm run build` | Type-check the project and create a production build |
| `npm run lint` | Run TypeScript type-checking |
| `npm run preview` | Preview the production build locally |

## Environment Variables

The repository includes `.env.example` as a reference for optional database, authentication, payment, AI, and image-storage services.

Copy it before configuring integrations:

```powershell
Copy-Item .env.example .env
```

The current storefront is primarily client-side; the example database, API, payment, and AI values are not required to run the demo locally unless those integrations are implemented and connected.

## Production Build

```powershell
npm run build
npm run preview
```

The generated production files are written to the `dist` directory.

## Project Structure

```text
public/
  images/          Product, category, banner, and guide assets
src/
  components/      Shared UI and storefront components
  context/         Cart, wishlist, units, and recently viewed state
  data/            Catalog and astrology data
  pages/           Route-level application pages
  services/        Service and astrology helper modules
  types/           TypeScript data models
prisma/
  schema.prisma    Database schema
```

## Disclaimer

Astrology and gemstone guidance in the application is for informational and traditional-interest purposes only. It should not replace advice from a qualified professional.
