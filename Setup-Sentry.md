# Enabling Sentry Error Monitoring

wexCommerce supports error monitoring through Sentry (https://sentry.io), which captures runtime exceptions and performance metrics. This is useful for diagnosing backend issues in production or staging environments.



## Prerequisites

1. Create a free account at https://sentry.io.
2. Create a new **Node.js** project in Sentry for the wexCommerce backend.
3. Copy the provided DSN URL.



## Configuration

Sentry integration is optional and controlled by environment variables in the backend.

### Update your `backend/.env`:
```env
BC_ENABLE_SENTRY=true
BC_SENTRY_DSN_BACKEND=https://your_dsn@o0.ingest.sentry.io/your_project_id
```

Do not commit the real DSN to version control.


## How It Works

- When `BC_ENABLE_SENTRY=true` and `BC_SENTRY_DSN_BACKEND` is defined, the backend initializes Sentry at startup.
- Runtime errors (especially in `try/catch` blocks or unhandled routes) are automatically reported to Sentry.
- The integration complements the existing Winston-based logging system.



## Testing Sentry Integration

To verify Sentry is working:

1. Temporarily set `BC_ENABLE_SENTRY=true` and use a real DSN.
2. Trigger an error in a controller:
```js
   throw new Error('Test Sentry integration')
```
3. Check your Sentry dashboard under **Issues**.



## Notes

- Sentry is only enabled if both:
  - `BC_ENABLE_SENTRY=true`
  - `BC_SENTRY_DSN_BACKEND` is set
- You can safely use wexCommerce without Sentry if you prefer other monitoring solutions.



## Related Files

- `config/sentry.ts` - Sentry integration and centralized config module
- `config/logger.ts` - Automatically reports errors to Sentry if enabled
- `app.ts` - Sentry Express middleware is attached if enabled
- `index.ts` - Sentry is initialized if enabled
