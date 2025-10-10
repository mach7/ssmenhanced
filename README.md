## Subscription Service Manager Enhanced (SSM Enhanced)

WordPress plugin for simple product and subscription sales with a lightweight cart, Stripe checkout, optional auto account creation, API key issuance/renewal, product webhooks, and Gutenberg blocks.

Version: 1.8.0 • Author: FrostLine Works

### Features
- **Products & Categories**: Create products with price, digital/subscription flags, interval (monthly/yearly), and per-product webhooks.
- **Cart & Checkout**: Shortcode and block-based UI with Stripe Card Element payment.
- **Guest checkout with account creation**: If the buyer isn’t logged in, the plugin collects name/email, creates the account, and signs them in.
- **Subscription tracking**: Stores per-user subscriptions and expiry, daily renewal reminders, and expiration handling.
- **API keys**: Creates or updates a user API key on purchase/renewal; expires on cancellation or failure.
- **Webhooks**: Per-product purchase/renewal/cancel webhooks with optional HMAC signature.
- **Gutenberg blocks**: Add-to-Cart, Checkout, and Subscription Account blocks; shortcode migration tool (UI + WP‑CLI).

### Requirements
- WordPress 6.3+ (tested up to 6.3)
- PHP 7.4+
- Required plugin: `flwsecureupdates` (provides `FLW_Plugin_Library` menus)
- Stripe account and API keys

### Installation
1. Place this folder in `wp-content/plugins/ssmenhanced` (or zip and upload via the WP admin).
2. Activate “Subscription Service Manager Enhanced” in Plugins.
3. Ensure the required plugin `flwsecureupdates` is active.
4. Set your Stripe keys in WordPress options (UI may come from your environment; otherwise use WP‑CLI):

```bash
wp option update flw_stripe_public_key pk_live_XXXXXXXXXXXXXXXXXXXX
wp option update flw_stripe_secret_key sk_live_XXXXXXXXXXXXXXXXXXXX
```

### Admin Pages (SSM Manager)
- **Products**: Manage products. Fields include:
  - `name`, `description`, `price`, `digital` (checkbox)
  - `subscription` (checkbox), `subscription_interval` (monthly|yearly), `subscription_price`
  - `subscription_user_role` (role to grant on purchase; defaults to `subscriber`)
  - `webhook_purchase_url`, `webhook_cancel_url`, `webhook_secret` (HMAC key for signing payloads)
- **Categories**: Create and assign categories to products.
- **API Keys**: View issued keys, expire or reissue for a user.
- **Error Logs**: Simple viewer for `wp-content/debug.log` with filter and clear controls.
- **Instructions**: In‑dashboard quick guide.
- **Settings**: Includes content migration from shortcodes to blocks.

### Shortcodes
- `[[ssm_add_to_cart product_id="123"]]` – Render a product card with Add to Cart.
- `[[ssm_checkout]]` – Render cart table + Stripe payment form (uses Stripe Elements).
- `[[ssm_subscription_account]]` – Show current user’s API key and expiry.

### Gutenberg Blocks
Server-rendered blocks that map to the shortcodes above:
- `SSM: Add to Cart` (`ssm/add-to-cart`) – pick a product in the block settings.
- `SSM: Checkout` (`ssm/checkout`)
- `SSM: Subscription Account` (`ssm/subscription-account`)

Editor product selector uses a protected REST API for options:
- `GET /wp-json/ssm/v1/products` (permission: `edit_posts`)

### Checkout Flow (Stripe)
1. User adds items via “Add to Cart”.
2. On the checkout page, Stripe Card Element is rendered. If the user is not logged in, name & email are required.
3. The plugin creates a Stripe PaymentIntent and returns a `client_secret` to the browser.
4. Client confirms card payment; server verifies the PaymentIntent and processes each product in the cart:
   - Creates or updates the user’s API key and expiry date
   - Upserts `ssm_user_subscriptions` rows
   - Triggers the product’s purchase webhooks
5. Cart is cleared on success.

Notes:
- For guests, an account is created and the user is signed in before payment confirmation. If any product in the cart is a subscription and specifies a `subscription_user_role`, that role is assigned.

### Stripe Webhook (optional but recommended)
Configure your Stripe webhook to `https://your-domain.com/?ssm_webhook=stripe` for these events:
- `checkout.session.completed`
- `invoice.payment_succeeded` (renews existing subscriptions and extends expiry)
- `customer.subscription.deleted`
- `invoice.payment_failed`

On renewal success, the plugin extends `valid_to` for the affected subscriptions and triggers product renewal webhooks. On cancellation/failure, API keys and subscriptions are expired and cancel webhooks are emitted.

### Product Webhooks (Outgoing)
Per product, you can configure `webhook_purchase_url` and `webhook_cancel_url`. The plugin emits JSON payloads for events: `purchase`, `renewal`, `cancel`.

Headers:
- `Content-Type: application/json`
- `X-SSM-Event: purchase|renewal|cancel`
- `X-SSM-Idempotency: <uuid>`
- `X-SSM-Signature: sha256=<hmac>` (present when `webhook_secret` is set)

Payload example:
```json
{
  "event": "purchase",
  "user_id": 123,
  "email": "user@example.com",
  "product_id": 42,
  "quantity": 1,
  "api_key": "redacted",
  "valid_to": "2025-01-01 00:00:00",
  "transaction_id": "pi_12345",
  "occurred_at": "2025-01-01T00:00:00Z",
  "idempotency_id": "550e8400-e29b-41d4-a716-446655440000"
}
```

Delivery has up to 3 attempts with a small backoff. Treat `X-SSM-Idempotency` as unique per event to avoid double-processing.

### Database
On activation the plugin creates/updates tables (prefixed by your WP table prefix):
- `ssm_products` – products and settings (including `subscription_user_role`, webhook fields)
- `ssm_product_categories` – category list
- `ssm_product_category` – product↔category relationship
- `ssm_user_subscriptions` – per-user product subscription status and `valid_to`

### Cron & Emails
- Daily hook `ssm_daily_cron` sends renewal reminder emails at 7, 3, and 0 days before expiry.
- If `valid_to` is in the past, subscriptions are expired and cancel webhooks are fired.

### Content Migration
Convert shortcodes to blocks across public post types:
- Admin: SSM Manager → Settings → “Migrate Shortcodes to Blocks”
- WP‑CLI: `wp ssm migrate-shortcodes`

### Development Notes
- Front-end JS is in `assets/js/ssm-front.js`; enqueued on pages where shortcodes/blocks render.
- Blocks live under `blocks/*` and are registered via `register_block_type()` (no build step required).

### Changelog
See `changelog.txt`.

### Support / Contact
Created by FrostLine Works — `https://frostlineworks.com`.

