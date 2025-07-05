## Table Of Contents
   1. [Security Practices](https://github.com/aelassas/wexcommerce/wiki/Advanced-Features#security-practices)
   1. [Monitoring & Logging](https://github.com/aelassas/wexcommerce/wiki/Advanced-Features#monitoring--logging)
   1. [Deployment & Hosting](https://github.com/aelassas/wexcommerce/wiki/Advanced-Features#deployment--hosting)
   1. [Analytics & Tracking](https://github.com/aelassas/wexcommerce/wiki/Advanced-Features#analytics--tracking)

## Security Practices

wexCommerce prioritizes security across all layers of the platform:

- **Authentication**: The backend uses JWT (JSON Web Tokens) for secure and stateless authentication. Tokens are signed with a secret and validated on each request to protect user sessions.
- **Refresh Tokens**: Long-lived refresh tokens are securely issued and rotated to maintain user sessions without exposing credentials.
- **Secure Headers**: Security-related HTTP headers are enforced using the `helmet` middleware to protect against common vulnerabilities such as clickjacking and MIME sniffing.
- **CORS Policies**: Configured to allow only trusted domains to interact with the backend.
- **Rate Limiting**: Protects against brute-force attacks and abusive traffic patterns.
- **HTTPS in Production**: All production traffic is served over HTTPS to ensure encrypted communication.
- **Secure Payments**: Integrated with Stripe and PayPal using tokenized and encrypted transactions.

## Monitoring & Logging

Logging and debugging are vital for observability and diagnostics:

- **Backend Logging**: Uses Winston, a flexible and extensible logging library that supports multiple transports (console, file, remote).
- **MongoDB Debug Mode**: Can be enabled in `backend/.env` to trace database operations:
  
```env
WC_DB_DEBUG=true
```

You can find more details about logging [here](https://github.com/aelassas/wexcommerce/wiki/Logs).

wexCommerce supports error monitoring through Sentry (https://sentry.io), which captures runtime exceptions and performance metrics. This is useful for diagnosing backend issues in production or staging environments. You can find more details [here](https://github.com/aelassas/wexcommerce/wiki/Setup-Sentry).


## Deployment & Hosting

wexCommerce supports multiple deployment strategies:

- **Docker Support**: Includes Docker and Docker Compose for development and production setups.
- **VPS Hosting**: The app can also be deployed manually on virtual private servers (self-hosted).
- **Static File Delivery**: Uses Express to serve frontend static assets.
- **Environment Configuration**:
  - All environments (development, staging, production) are configured via `.env` files.
  - Self-hosted Deployment instructions and required variables are documented [here](https://github.com/aelassas/wexcommerce/wiki/Installing-(Self%E2%80%90hosted)).
  - Docker Deployment instructions and required variables are documented [here](https://github.com/aelassas/wexcommerce/wiki/Installing-(Docker)).

## Analytics & Tracking

- **Google Analytics**: The frontend includes optional integration with Google Analytics. Configured via:

```env
NEXT_PUBLIC_WC_GOOGLE_ANALYTICS_ENABLED=false
NEXT_PUBLIC_WC_GOOGLE_ANALYTICS_ID=G-XXXXXXXXXX
```

- Analytics support:
  - Page view tracking in SPA mode
  - Environment-aware logic (disabled in development)
  - GDPR-friendly implementation

Configuration is located in `frontend/.env`.

