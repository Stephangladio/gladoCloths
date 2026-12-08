# GLADO: Fashion E-commerce Frontend

A responsive clothing store frontend built with React, TypeScript, Vite and Tailwind CSS.

**Live demo:** https://glado-cloths.vercel.app

<!-- Add 3-4 screenshots here: home, product page, cart, mobile view -->
<!-- ![Home page](./screenshots/home.png) -->

## Features

- Product listing with search, category filtering and sorting
- Men and Women category pages
- Product detail page with size and quantity selection
- Shopping cart (quantity updates, remove items) and wishlist
- Multi-step checkout: address form with validation, payment method selection, order confirmation
- Login and registration pages
- Profile page with order history
- Custom 404 page and error boundary
- Fully responsive layout (mobile, tablet, desktop)

## Tech Stack

- React + TypeScript
- Vite
- Tailwind CSS
- React Router
- Context API for cart, wishlist and auth state
- Deployed on Vercel

## Run Locally

```bash
git clone https://github.com/Stephangladio/gladoCloths.git
cd gladoCloths
npm install
npm run dev
```

Build for production:

```bash
npm run build
npm run preview
```

## Known Limitations

- Authentication is a frontend-only demo. Accounts are stored in the browser's
  LocalStorage and passwords are not secured. Do not enter a real password.
- Orders, cart and wishlist are also stored in LocalStorage (no backend yet).
- The payment step is a demo and does not process real payments.

## Roadmap

- Real authentication with Supabase (hashed passwords, secure sessions)
- Database for products and orders
- Razorpay payment integration (test mode)
- Performance and SEO improvements (Lighthouse)

## Author

Stephan Gladio J | [GitHub](https://github.com/Stephangladio)