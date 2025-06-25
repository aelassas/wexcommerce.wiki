## wexCommerce Software Architecture

This section provides a comprehensive overview of the **wexCommerce platform architecture**, covering:

- ✅ Backend (Backend server)
- 💻 Frontend (Customer Web App)
- 🛠️ Admin Panel (Admin Dashboard)

wexCommerce is built using modern technologies with a strong emphasis on **TypeScript**, scalability, modularity, and developer experience.

### Technologies Overview

| Component      | Technologies Used                                              |
|----------------|----------------------------------------------------------------|
| **Backend**    | Node.js, Express.js, MongoDB, JWT, Stripe SDK, PayPal SDK      |
| **Frontend**   | Next.js, MUI, Stripe, PayPal                                   |
| **Admin Panel**| Next.js, MUI                                                   |
| **Shared**     | TypeScript, ESLint, Husky                                      |

### TypeScript Across the Stack

wexCommerce uses **TypeScript** for all backend and frontend codebases for the following reasons:

- Provides strong static typing
- Enhances code readability and maintainability
- Enables better developer tooling and autocomplete
- Improves reliability and testability

Shared types are stored in a dedicated package: `./packages/wexcommerce-types`

## Backend
<!--
<p align="center">
  <img src="https://wexcommerce.github.io/content/wexcommerce-architecture.drawio.png?raw=true" alt="wexCommerce API Architecture" width="500" />
</p>
-->

The **wexCommerce Backend** is built using **Node.js**, **Express**, and **MongoDB**. It follows the **MVC architecture** and serves as the backend for the admin panel and frontend.

**Security:**  
Uses **JWT** for authentication with public and private routes. Middlewares are used for validating requests and enforcing authentication.

**Main Entry Points:**

- `./backend/src/index.ts`: Main backend entry point
- `./backend/src/app.ts`: Express app and middleware setup
- `./backend/src/stripe.ts`: Stripe payment integration
- `./backend/src/paypal.ts`: PayPal integration

**Structure:**

```
/backend
├── src/
│   ├── common/           # common utilities
│   ├── config/           # Environment configs
│   ├── controllers/      # Business logic
│   ├── lang/             # i18n translations
│   ├── middlewares/      # Auth, error handling, etc.
│   ├── models/           # Mongoose models
│   ├── payment/          # Stripe, PayPal, and payment integration handlers
│   ├── routes/           # Express route handlers
│   ├── setup/            # Setup and reset scripts
│   ├── app.ts            # App instance
│   └── index.ts          # API bootstrap
├── __tests__/            # Jest unit tests
```

## Frontend

The **frontend web app** is built with **Next.js** and **MUI**. It allows users to search for available products, view details, and complete checkout via Stripe or PayPal.

**Key Features:**

- Live search (products)
- Real-time availability and pricing
- Secure Stripe & PayPal checkout
- User account management

**Structure:**

```
/frontend
├── src/
│   ├── app/              # Route-level pages
│   ├── common/           # Common utilities
│   ├── components/       # Reusable UI components
│   ├── config/           # Environment configs
│   ├── context/          # React Contexts
│   ├── lib/              # server actions
│   ├── lang/             # localization
│   ├── styles/           # CSS
│   ├── types/            # TypeScript Types
│   ├── middleware.ts     # Middlewares
```

Type definitions are shared from: `./packages/wexcommerce-types`

## Admin Panel

The **admin panel** is also built with **Next.js** and **MUI**. It provides tools for platform admins.

**Admin Capabilities:**

- Manage products, users, orders, settings
- View platform-wide orders and stats

**Structure:**

```
/admin
├── src/
│   ├── app/              # Route-level pages
│   ├── common/           # Common utilities
│   ├── components/       # Reusable UI components
│   ├── config/           # Environment configs
│   ├── context/          # React Contexts
│   ├── lib/              # server actions
│   ├── lang/             # localization
│   ├── styles/           # CSS
│   ├── types/            # TypeScript Types
│   ├── middleware.ts     # Middlewares
```

Type definitions are shared from: `./packages/wexcommerce-types`

## Shared Packages

wexCommerce uses a monorepo layout with shared packages:
```
/packages
├── wexcommerce-types/      # Shared TypeScript interfaces and models
├── wexcommerce-helper/     # Common utilities (dates, formatting, etc.)
├── reactjs-social-login/   # Social login utility (Google, Apple, Facebook, etc.)
```

These packages are used across backend, frontend, admin panel, and mobile app for consistency.

## Architecture Principles

- ✅ Modularity: Each component is cleanly separated and easy to maintain.
- 🧠 Type-Safety: Powered by TypeScript, with shared types and validation.
- 🔁 Reusability: Core logic is abstracted into shared packages.
- 🌍 Internationalization: Supports multiple languages with i18n.
- 🔒 Security: Enforced via JWT, role-based access, and validation layers.