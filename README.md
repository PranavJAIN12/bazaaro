# Bazaaro

Full-stack e-commerce web application built with **Next.js**, **Redux Toolkit**, **MongoDB**, **NextAuth**, **Stripe**, and **ShadCN UI**.

---

## Overview

Bazaaro implements a complete online storefront workflow: browsing and searching products, managing cart state with Redux Toolkit and MongoDB persistence, authenticating users with NextAuth, storing shipping addresses, and processing checkout with Stripe.

## Key Features

- **Product Browsing & Search** — Listing, product detail pages (`app/products/[id]`), and search (`app/search`)
- **Authentication** — Sign up, login, password hashing (`bcryptjs`), and session management via NextAuth (`@next-auth/mongodb-adapter`)
- **Cart State Management** — Client-side state with Redux Toolkit (`redux/CartSlice.js`, `redux/Store.js`) backed by cart API endpoints
- **Address & Profile Management** — User profile (`app/profile/[id]`) and saved address endpoints
- **Stripe Checkout** — Hosted checkout flow with dedicated success and cancel routes (`app/success`, `app/cancel`)
- **Modern UI** — Responsive interface built with Tailwind CSS, Radix / ShadCN UI, and dark/light theme support (`next-themes`)

## Tech Stack

| Layer | Technologies |
|---|---|
| **Frontend** | Next.js (App Router), React, Redux Toolkit, Tailwind CSS, Radix / ShadCN UI, Lucide Icons |
| **Backend & APIs** | Next.js App Router API routes & Server Actions |
| **Database** | MongoDB, Mongoose |
| **Auth** | NextAuth, `bcryptjs` |
| **Payments** | Stripe (`stripe`, `@stripe/stripe-js`) |

## Project Structure

```text
app/
├── actions/              # Server actions
├── api/
│   ├── address/          # Address management endpoint
│   ├── auth/[...nextauth]/
│   ├── cart/             # Cart CRUD endpoints
│   ├── checkout/         # Stripe checkout session creation
│   └── register/         # User registration endpoint
├── cart/                 # Shopping cart page
├── login/ & signup/      # Authentication pages
├── products/             # Catalog and product detail routes
├── profile/[id]/         # User profile page
├── search/               # Product search results
├── success/ & cancel/    # Stripe checkout return pages
models/                   # Mongoose schemas (user, cart)
queries/                  # Database query helpers
redux/                    # Redux store, provider, and cart slice
components/               # Reusable UI components
lib/                      # Database & utility helpers
```

## Getting Started

### Prerequisites

- Node.js 18+
- MongoDB database (local or Atlas)
- Stripe account (test mode keys for local development)

### Installation

```bash
git clone https://github.com/PranavJAIN12/bazaaro.git
cd bazaaro
npm install
```

### Environment Variables

Create a `.env.local` file in the project root:

```env
MONGO_DB_CONNECTION_STRING=
NEXTAUTH_SECRET=
STRIPE_PUBLISHABLE_KEY=
STRIPE_SECRET_KEY=
```

### Run Locally

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) in your browser.

## Available Scripts

- `npm run dev` — Start the development server (`next dev --turbopack`)
- `npm run build` — Build for production
- `npm run start` — Start the production server
- `npm run lint` — Run ESLint

## Contributing

Issues and pull requests are welcome for bug fixes or documentation improvements.
