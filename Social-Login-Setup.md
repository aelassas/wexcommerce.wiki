### Social Login Setup (Google, Apple, Facebook)

wexCommerce supports social login integration through **Google**, **Apple**, and **Facebook**. To enable these authentication providers, you need to create developer credentials for each provider and configure your `frontend/.env` file accordingly.

#### Prerequisites

Before getting started, make sure the following environment variables are correctly configured in your `backend/.env` file. These settings are essential for authentication to work properly. If any of them are misconfigured, login and session handling may fail.

```env
WC_AUTH_COOKIE_DOMAIN=localhost  
WC_ADMIN_HOST=http://localhost:8001/  
WC_FRONTEND_HOST=http://localhost/
```

Replace `localhost` with your actual domain name.

For example, if your admin panel is accessible at `https://admin.domain.com/`, set the variables as follows:
```env
WC_AUTH_COOKIE_DOMAIN=domain.com
WC_ADMIN_HOST=https://admin.domain.com/  
WC_FRONTEND_HOST=https://domain.com/  
```

**Notes:**

- `WC_AUTH_COOKIE_DOMAIN` should be a top-level domain (e.g., `domain.com`) — not a subdomain — to allow cookie sharing between the admin panel and frontend.
- Use HTTPS in production environments (e.g., `https://admin.domain.com/`, `https://domain.com/`).


#### 1. Google Authentication

To enable Google Sign-In:

1. Go to the [Google Cloud Console](https://console.cloud.google.com/apis/credentials).
2. Create a new **OAuth 2.0 Client ID** under **APIs & Services > Credentials**.
3. Choose **Web Application** as the application type.
4. Add your **authorized JavaScript origins** and **redirect URIs** (e.g., `https://yourdomain.com`).
5. Copy the **Client ID** and set it in your `backend/.env` file:
   ```env
   WC_GOOGLE_CLIENT_ID=your-google-client-id
   ```
6. Copy the **Client ID** and set it in your `frontend/.env` file:
   ```env
   NEXT_PUBLIC_WC_GG_APP_ID=your-google-client-id
   ```
7. Make sure the OAuth consent screen is properly configured and published for external use.

#### 2. Apple Authentication

To enable Apple Sign-In:

1. Go to the [Apple Developer Account Portal](https://developer.apple.com/account/resources/).
2. Register a new **Service ID** and enable **Sign in with Apple**.
3. Configure your **Web Authentication** settings:
   - Add your domain.
   - Add a return URL (e.g., `https://yourdomain.com/apple/callback`).
4. Generate a **key** for the service:
   - Save your **Client ID**, **Team ID**, **Key ID**, and **Private Key (.p8 file)**.
5. Set the Apple Service ID in your `backend/.env` file:
   ```env
   WC_APPLE_CLIENT_ID_WEB=your-apple-service-id
   ```
6. Set the Apple Service ID in your `frontend/.env` file:
   ```env
   NEXT_PUBLIC_WC_APPLE_ID=your-apple-service-id
   ```
7. You may need to configure backend Apple token verification using the private key.
8. Open `frontend/src/components/SocialLogin.tsx` and set `apple` to `true`:
```tsx
const SocialLogin = ({
  facebook,
  apple = true,
  google = true,
  redirectToHomepage,
  reloadPage,
  className,
  onError,
  onSignInError,
  onBlackListed }: SocialLoginProps) => {
```

#### 3. Facebook Authentication

To enable Facebook Login:

1. Go to the [Facebook Developers Console](https://developers.facebook.com/apps/).
2. Create a new app and choose **Consumer** as the app type.
3. In the app dashboard, add **Facebook Login** as a product.
4. Under **Facebook Login > Settings**, configure:
   - Your **redirect URI** (e.g., `https://yourdomain.com/facebook/callback`)
   - Your **valid OAuth redirect URIs**
   - Your **app domain**
5. Copy the **App ID** and **App Secret** then set them in your `backend/.env` file:
   ```env
   WC_FACEBOOK_APP_ID=your-facebook-app-id
   WC_FACEBOOK_APP_SECRET=your-facebook-app-secret
   ```
6. Copy the **App ID** and set it in your `frontend/.env` file:
   ```env
   NEXT_PUBLIC_WC_FB_APP_ID=your-facebook-app-id
   ```
7. Set the app to **Live Mode** to allow login from external users (non-admin/test users).
8. Open `frontend/src/components/SocialLogin.tsx` and set `facebook` to `true`:
```tsx
const SocialLogin = ({
  facebook = true,
  apple,
  google = true,
  redirectToHomepage,
  reloadPage,
  className,
  onError,
  onSignInError,
  onBlackListed }: SocialLoginProps) => {
```

#### Notes

- Restart the development server after updating any `.env` values.
- On production, restart backend server (wexcommerce service) and re-deploy the frontend after updating any `.env` values.
- Make sure your OAuth domains are secured with **HTTPS** and match the configured URIs for each provider.
