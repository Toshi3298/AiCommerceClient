# AiCommerce Client

[Türkçe](README.md) | **English**

The Angular frontend of an AI-powered e-commerce application. It has two parts: the store for customers and the admin panel for managers.

The backend lives in a separate repository: [AiCommerceApi](https://github.com/Toshi3298/AiCommerceApi).

## Features

**Store**

- Home page, product list and product details.
- Search box with autocomplete, and a quick-view window for products.
- **AI search** (`/ai-search`): find products with a natural sentence like "cheapest Samsung phone under 20,000 TL".
- **Bia shopping assistant:** a chat window on store pages. It searches products, shows details and adds to the cart after the user confirms.
- Register and log in, cart, checkout, my orders and order details.

**Admin panel** (`/admin`, Admin role only)

- Dashboard
- Product, category and order management; changing order status

## Tech stack

| Area | Technology |
|---|---|
| Framework | Angular 21 (standalone components), TypeScript |
| UI | PrimeNG 21, Tailwind CSS 4, PrimeIcons |
| Charts | Chart.js |
| Template | Built on the [Sakai](https://github.com/primefaces/sakai-ng) admin template |
| Hosting | Vercel |

## Project structure

```
src/app/
  core/
    services/       API services (auth, product, cart, order, ai-search, bia-agent, admin-*)
    guards/         authGuard (login required), adminGuard (Admin role required)
    interceptors/   auth.interceptor: adds the JWT token to every request
    models/         API data types
  shared/           shared components (ai-shopping-assistant, product-search-autocomplete, product-quick-view ...)
  pages/            pages (store-home, products, ai-search, cart, checkout, orders, admin-* ...)
  layout/           panel menu and shell
src/environments/   API URL (local and production)
src/assets/         template assets (git submodule)
```

## Getting started

### Requirements

- Node.js 20 or later
- A running [AiCommerceApi](https://github.com/Toshi3298/AiCommerceApi). Locally it runs at `http://localhost:5041` by default.

### Run

`src/assets` is a git submodule, so clone the repository like this:

```bash
git clone --recurse-submodules https://github.com/Toshi3298/AiCommerceClient.git
cd AiCommerceClient
npm install
npm start
```

If you already cloned it without submodules, run `git submodule update --init`.

The app opens at `http://localhost:4200`. The API's CORS settings allow this address.

### API URL

| File | Environment | URL |
|---|---|---|
| `src/environments/environment.ts` | local | `http://localhost:5041/api` |
| `src/environments/environment.production.ts` | production | the deployed API (Azure Container Apps) |

### Other commands

```bash
npm run build    # production build into dist/
npm test         # unit tests (Karma + Jasmine)
npm run format   # format with Prettier
```

## Deployment

The app is deployed on Vercel. `vercel.json` rewrites every path to `index.html`, so refreshing a page does not break Angular routing.

## License

MIT. See `LICENSE.md` (license of the Sakai template).
