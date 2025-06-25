# wexCommerce Software Architecture

This section provides a comprehensive overview of the **wexCommerce platform architecture**, covering:

- ✅ Backend (Backend server)
- 💻 Frontend (Customer Web App)
- 🛠️ Admin Panel (Admin Dashboard)

wexCommerce is built using modern technologies with a strong emphasis on **TypeScript**, scalability, modularity, and developer experience.

## Technologies Overview

| Component      | Technologies Used                                              |
|----------------|----------------------------------------------------------------|
| **Backend**    | Node.js, Express.js, MongoDB, JWT, Stripe SDK, PayPal SDK      |
| **Frontend**   | Next.js, MUI, Stripe, PayPal                                   |
| **Admin Panel**| Next.js, MUI                                                   |
| **Shared**     | TypeScript, ESLint, Husky                                      |

## TypeScript Across the Stack

All core components of wexCommerce are written in TypeScript, including backend APIs, web apps, and the mobile app. Shared types and interfaces live in a centralized package to maintain consistency between the different apps.

### Shared Types

- Shared types are defined in: `./packages/wexcommerce-types`
- Ensures consistent request/response models across all clients

## Backend
<!--
<p align="center">
  <img src="https://wexcommerce.github.io/content/wexcommerce-architecture.drawio.png?raw=true" alt="wexCommerce API Architecture" width="500" />
</p>
-->

The wexCommerce Backend is a modular, scalable REST API built using Node.js, Express, and MongoDB, following the Model-View-Controller (MVC) architectural pattern. It serves as the central data and business logic layer for all platform clients, including the customer-facing frontend web app, the admin panel, and the mobile app.

This unified API architecture ensures consistent data handling, centralized security, and maintainable code across the ecosystem. The backend is designed to be:

- **Modular:** Clean folder structure and reusable components (controllers, models, middlewares)
- **Extensible:** Easy to add new features, such as additional payment providers or modules
- **Secure:** JWT-based authentication, middleware-based authorization, and robust request validation
- **Scalable:** Supports high concurrency and real-time updates with efficient MongoDB queries and indexing

In addition to core CRUD operations, the backend also handles:

- User authentication and authorization
- Payment processing via Stripe and PayPal
- Booking availability and scheduling
- Location-based search and filtering
- Push notification triggers
- Multi-language support through dynamic i18n content

The backend also includes setup scripts for data seeding, environment configuration, and test coverage to streamline development, testing, and deployment.

### Security

- Uses JWT for user authentication (access & refresh tokens)
- Public and private routes protected via middleware
- Input validation, sanitization, and error handling via middlewares

### Core Entry Points

- `src/index.ts`: Entry point and server bootstrap
- `src/app.ts`: Express app creation, middleware registration
- `src/payment/stripe.ts`: Stripe integration (checkout, webhooks)
- `src/payment/paypal.ts`: PayPal integration

### Structure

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

The Frontend Web App is built with Next.js and MUI, offering a smooth shopping experience for customers.

### Features

- Live search (products)
- Real-time availability and pricing
- Secure Stripe & PayPal checkout
- User account management

## Structure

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

## Admin Panel

The Admin Panel provides management tools for platform admins, also built with Next.js and MUI for fast loading and rich interactions.

### Admin Capabilities

- Manage products, users, orders, settings
- View platform-wide orders and stats

### Structure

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