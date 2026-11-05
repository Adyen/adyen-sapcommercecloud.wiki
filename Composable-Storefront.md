The `@adyen/adyen-spartacus` library replaces the payment step of SAP Composable Storefront (Spartacus) with the Adyen Web Drop-in. It calls the plugin's OCC endpoints (extension `adyenocc`).

## Compatibility

| Component | Version |
|---|---|
| `@adyen/adyen-spartacus` | 1.6.0 |
| Adyen plugin for SAP Commerce Cloud | 13.6.0 |
| Angular | `^21.1.0` |
| Composable Storefront (Spartacus) | 221121.7.0 |
| `@adyen/adyen-web` (peer dependency) | `^6.46.0` |
| `@google-pay/button-angular` (Google Pay button) | `^3.2.1` |
| Node.js | `^20.19.0`, `^22.12.0` or `>=24.0.0` |

Use library 1.6.0 with plugin 13.6.0. The library is not published on npmjs.com: build it from source and publish it to your own registry.

## Backend prerequisites

1. **Extensions.** Install the plugin with `adyenocc` (it requires `commercewebservices` and `adyenwebcommons`, which requires `adyenv6core`) and a notification extension: the order confirmation page waits for the payment status that the webhook sets. See [Installation](Installation), [Configuration](Configuration) and [Webhooks and Order Management](Webhooks-and-Order-Management).
2. **Return URLs.** After a redirect or 3D Secure payment, Adyen sends the shopper to OCC, which redirects to the storefront. Set both base URLs in `local.properties`:

   ```properties
   # Storefront URL with a trailing slash; the shopper lands on
   # <value><baseSiteId>/<language>/<currency>/adyen/redirect/<orderCode>
   adyen.spartacus.baseurl=https://<your-storefront-host>/
   # Public OCC URL; Adyen returns the shopper to <value>/v2/<baseSiteId>/adyen/redirect
   webroot.commercewebservices.https=https://<your-host>/occ
   ```

   The defaults are `http://localhost:4200/` and `https://localhost:9002/occ`. The storefront must use the default URL layout of base site, language and currency.
3. **CORS.** Add the storefront origin to the platform property `corsfilter.commercewebservices.allowedOrigins` (default `http://localhost:4200 https://localhost:4200`).
4. **Client key.** The Drop-in runs in the browser with the client key of the merchant account. Add the storefront origin to the allowed origins of that key in the Customer Area ([Adyen documentation](https://docs.adyen.com/development-resources/client-side-authentication/)).
5. **CMS content.** Import the pages and components below once.

### CMS content

The library files are in the repository under `projects/adyen/adyen-spartacus/import/`, not in the npm package. The subscriptions file is part of the plugin.

| File | Creates |
|---|---|
| `adyen-payment-details.impex` | Page `/checkout/adyen-payment-details`, payment status on the order confirmation page, express buttons on the cart and product pages |
| `adyen-data-collection.impex` | Data collection component in the footer |
| `adyen-remove-stored-cards.impex` | My Account page `/my-account/stored-cards` and its menu link |
| `adyensubscriptionconnector/.../import/spartacus/cms-content.impex` | My Account page `/my-account/subscriptions` (needs the [subscription connector](Subscription-Billing)) |

Before you import:

- The files target `electronics-spaContentCatalog`; change `$contentCatalog` for your catalog.
- The library files write the Staged version only. Synchronize the catalog afterwards.
- They replace the component lists of the slots `FooterSlot`, `BodyContent-orderConfirmation`, `CenterRightContentSlot-cartPage` and `ProductSummarySlot`. Merge the lists first if you changed these slots.

## Install the library

1. Build and publish the package from the library repository. Its `.npmrc` points the `@spartacus` scope to `http://localhost:4873`, so run a local registry that proxies npmjs.com (for example Verdaccio) or change the file before `npm install`. Publish the output of `lib:build`, not of `lib:watch`.

   ```bash
   npm install
   npm run lib:build       # output: dist/adyen/adyen-spartacus
   cd dist/adyen/adyen-spartacus
   npm publish --registry https://<your-registry>
   ```

2. In the storefront application, point the `@adyen` scope to your registry and install the library with its peer packages. The registry must also serve `@adyen/adyen-web` from npmjs.com, for example as a proxy.

   ```bash
   echo "@adyen:registry=https://<your-registry>" >> .npmrc
   npm install @adyen/adyen-spartacus@1.6.0 @adyen/adyen-web@^6.46.0 @google-pay/button-angular@^3.2.1
   ```

3. Import the Adyen Web styles in your global stylesheet: `@import '@adyen/adyen-web/styles/adyen.css';`

## Set up the storefront

Start from the two feature modules in `projects/adyen/adyen-spartacus/schematics/adyen-payment-step/files/` and copy them over the generated ones in `src/app/spartacus/features/checkout/` and `src/app/spartacus/features/order/`. They:

- register the checkout CMS components, including `CheckoutAdyenPaymentDetails`, and lazy-load the Spartacus checkout and order features;
- add the route `checkout/adyen-payment-details` and a checkout flow of three steps: delivery address, delivery mode, Adyen payment details (the order is placed from the Drop-in, so there is no review step);
- import `OrderConfirmationPaymentStatusModule`.

Then make two changes. In `checkout-feature.module.ts`, import the library modules. In `order-feature.module.ts`, map `OrderFacade` to `AdyenExpressOrderService` instead of `AdyenOrderService`: the Adyen components place orders through that service, so the confirmation page must read the same instance.

```typescript
// checkout-feature.module.ts
imports: [
  AdyenCheckoutModule,
  AdyenExpressCheckoutModule, // required by the payment step, even without express buttons
  AdyenPartialPaymentModule,  // gift cards and partial payments
  AdyenDataCollectionModule,
],

// order-feature.module.ts, providers
{ provide: OrderFacade, useExisting: AdyenExpressOrderService },
```

All imports come from `@adyen/adyen-spartacus`. Import them in the root injector (here through the feature modules that `AppModule` imports), never in a lazy-loaded module: `AdyenCheckoutModule` registers an HTTP interceptor and a root listener. The deprecated `AdyenPaymentsModule` bundles these four modules.

For My Account, also import `AdyenMyAccountModule` (it needs `AdyenCheckoutModule`) and `AdyenMySubscriptionsModule`.

### Duplicate-subscription messages

When the backend refuses a duplicate subscription (see [Subscription Billing](Subscription-Billing)), the library shows translated messages and a "Manage your subscriptions" link. Add two settings:

```typescript
provideConfig(<CartConfig>{ cart: { validation: { enabled: true } } }),
provideConfig(<I18nConfig>{ i18n: { resources: { en: { cart: adyenCartValidationTranslationsEn } } } }),
```

Without cart validation, a duplicate removed at checkout start is not reported. The second line adds the cart page warnings; with `i18n.backend`, add the keys `validation.subscriptionAlreadyOwned`, `validation.subscriptionLimitPerCart` and `validation.subscriptionQuantityLimit` to `cart.json` instead.

## Supported features

- **Drop-in payment step** with the payment methods returned by the backend, including cards (installments, Click to Pay), PayPal and Konbini vouchers. It reloads when the billing country changes.
- **3D Secure 2 and redirect payments**, with the return routes `adyen/redirect/:orderCode` and `adyen/redirect/error/...`.
- **Billing address** in the payment step: same as delivery, from the address book, or new (with optional company name, tax number, registration number).
- **Gift cards and partial payments** through the Drop-in balance check and order request.
- **Pay-later disclaimer** for open-invoice methods, when the backend provides one.
- **Payment status** on the order confirmation page, polled every 5 seconds, up to 30 times, until the webhook sets a result.
- **Express checkout** with Google Pay, Apple Pay and PayPal buttons on the product and cart pages, each enabled in the base store.
- **Stored cards** in My Account: list, remove and add (zero-amount authorization).
- **My Subscriptions** in My Account: subscriptions per billing platform, cancellation of renewal and change of payment method.
- **Data collection** script in the footer, when the base store enables it.
- **Logging** through `AdyenLoggerService`, which writes to the console in development mode only.

Not included: Amazon Pay express, POS terminals and Adyen Giving. See the matrix of all storefronts in [Payment Methods and Features](Payment-Methods-and-Features#feature-availability) and the endpoints the library calls in the [API Reference](API).

## Customization

**Components.** Replace a component with the standard Spartacus `cmsComponents` configuration.

| CMS component type | Component |
|---|---|
| `CheckoutAdyenPaymentDetails` | Payment step with the Drop-in |
| `AdyenOrderPaymentStatusComponent` | Payment status on the order confirmation page |
| `AdyenSpaExpressCheckoutCartPageComponent` | Express buttons on the cart page |
| `AdyenSpaExpressCheckoutProductPageComponent` | Express buttons on the product page |
| `AdyenSpaDataCollection` | Data collection script |
| `AdyenMyStoredCardsComponent` | Stored cards |
| `AdyenMySubscriptionsComponent` | My Subscriptions |

Subclass the exported services `AdyenOrderService`, `AdyenExpressOrderService` or `AdyenPartialPaymentService` and provide your class instead.

**Translations.** The library ships English only, in the chunks `adyenCheckout`, `paymentErrors`, `adyenCartModification`, `adyenMyAccount` and `adyenMySubscriptions`. Add a language or change a text through the Spartacus `i18n.resources` configuration with the same chunk and keys. Payment error texts are keyed `adyenPlaceOrderError.<errorCode>`, with the `errorCode` returned by the backend.

**Styling.** Override the classes in your global stylesheet, such as the express button wrappers `adyen-cart-express-btn` and `adyen-pdp-express-btn`. The offset of the subscription link below the global message is the CSS property `--adyen-subscription-link-top` (default `3.5rem`). The link target is the route `mySubscriptions` (default `my-account/subscriptions`), configurable in `routing.routes`.

Building and testing the library itself is described in the [library README](https://github.com/Adyen/adyen-spartacus#development).
