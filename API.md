This page lists the HTTP endpoints the plugin adds. You need it for the Composable Storefront (Spartacus) or a custom headless frontend. With the Accelerator JSP checkout the storefront calls the backend for you, and you can skip this page.

## Authentication

**OCC endpoints (`adyenocc`)** are part of the OCC v2 web application and follow its rules:

- The base URL is `https://<your-host>/occ/v2/<baseSiteId>`. OCC accepts HTTPS only.
- Calls carry an OAuth 2 bearer token from the OCC authorization server. Each method restricts the allowed roles with `@Secured`. All of them accept a customer token (`ROLE_CUSTOMERGROUP`), `ROLE_CUSTOMERMANAGERGROUP` and `ROLE_TRUSTED_CLIENT`. Endpoints marked † also accept a client-credentials token (`ROLE_CLIENT`). The cart delivery-address endpoint accepts `ROLE_GUEST` instead of `ROLE_CLIENT`.
- The redirect return endpoint has no token, because the shopper's browser comes back from the payment method.

**React checkout endpoints (`adyencheckoutaddonapi`)** are part of the Accelerator storefront web application:

- They use the shopper's storefront session (the session cookie). Almost all of them require a logged-in session (`@RequireHardLogIn`); only cart data, the address-form configuration and the donation endpoints do not.
- Every `POST`, `PUT` and `DELETE` must send the storefront CSRF token in the `CSRFToken` header. The React checkout reads the token from the `csrf-token` attribute of its root element.

**Errors.** A payment or validation error is returned as HTTP 400 with a JSON body such as `{"errorCode": "checkout.error.authorization.failed", "invalidFields": []}`. The `errorCode` is a message key that the frontend translates.

## OCC endpoints

Paths are relative to `/occ/v2/{baseSiteId}`. Request and response bodies are described in [Request and response bodies](#request-and-response-bodies).

### Checkout configuration

| Method | Path | Purpose |
|---|---|---|
| GET | `/users/{userId}/carts/{cartId}/adyen/checkout-configuration` | Payment methods and Adyen Web settings for the cart (client key, environment, locale, stored payment methods). Optional `shopperCountryCode` |
| GET | `/users/{userId}/carts/{cartId}/adyen/checkout-configuration/disclaimer` | Pay-later disclaimer text and link. Optional `shopperCountryCode` |
| GET | `/users/{userId}/carts/{cartId}/adyen/data-collection-configuration` | Configuration of the data collection component |
| GET | `/users/{userId}/adyen/checkout-configuration` | Adyen Web settings without a cart, for registering a card in My Account |

### Payment and order

| Method | Path | Purpose |
|---|---|---|
| POST | `/users/{userId}/carts/{cartId}/adyen/place-order` † | Send the payment data. Returns the order, or an Adyen action for the shopper to complete |
| POST | `/users/{userId}/adyen/additional-details` † | Send the result of an action; the plugin calls `/payments/details` |
| GET, POST | `/adyen/redirect` | Return URL of redirect payment methods. Calls `/payments/details` and redirects the browser to the Composable Storefront confirmation or error page, built from the property `adyen.spartacus.baseurl` |
| POST | `/users/{userId}/carts/{cartId}/adyen/payment/cancel` | The shopper canceled: restore the cart from the pending order in the session |
| POST | `/users/{userId}/adyen/payment-canceled/{orderCode}` † | Restore the cart from the pending order with this code |
| GET | `/users/{userId}/adyen/payment-status/{orderCode}` † | Payment status of an order, for polling after a redirect |
| POST | `/users/{userId}/carts/{cartId}/adyen/addresses/delivery` | Set the delivery address of the cart |
| POST | `/users/{userId}/adyen/addresses/billing` | Create a billing address that is not shown in the address book |

### Express checkout

| Method | Path | Purpose |
|---|---|---|
| GET | `/users/{userId}/adyen/checkout-configuration/express/PDP/{productCode}` | Express checkout configuration for a product page |
| GET | `/users/{userId}/carts/{cartId}/adyen/checkout-configuration/express/cart` | Express checkout configuration for the cart page |
| POST | `/users/{userId}/carts/{cartId}/adyen/express-checkout/apple/PDP`, `.../apple/cart` † | Place an order with an Apple Pay token from the product or cart page |
| POST | `/users/{userId}/carts/{cartId}/adyen/express-checkout/google/PDP`, `.../google/cart` † | The same for Google Pay |
| POST | `/users/{userId}/carts/{cartId}/adyen/express-checkout/paypal/PDP`, `.../paypal/cart` † | Start PayPal express checkout from the product or cart page |
| POST | `/users/{userId}/carts/{cartId}/adyen/express-checkout/paypal/submit/PDP` † | Submit the payment after the shopper approved it at PayPal |
| POST | `/users/{userId}/carts/{cartId}/adyen/express-checkout/paypal/update-order` † | Update the PayPal order (amounts, line items) before submission |

### Gift cards and partial payments

| Method | Path | Purpose |
|---|---|---|
| POST | `/users/{userId}/carts/{cartId}/adyen/giftcard/balance` | Check the balance of a gift card |
| POST | `/users/{userId}/carts/{cartId}/adyen/orders/partial-payment` | Create the Adyen order that tracks a gift card partial payment |

### Stored cards and My Account

| Method | Path | Purpose |
|---|---|---|
| GET | `/users/{userId}/adyen/stored-cards` † | List the shopper's stored cards |
| DELETE | `/users/{userId}/adyen/stored-cards/{id}` † | Remove a stored card |
| POST | `/adyen/zero-auth` | Register a card with a zero-value authorization |

## React checkout endpoints

Paths are relative to the storefront URL, including the context path, site and language, for example `https://<your-host>/<contextPath>/api/checkout/cart-data`.

| Method | Path | Purpose |
|---|---|---|
| GET | `/api/checkout/cart-data` | Session cart |
| GET | `/api/checkout/delivery-methods` | Supported delivery modes |
| POST | `/api/checkout/select-delivery-method` | Select a delivery mode (`deliveryMethodCode`) |
| GET | `/api/checkout/delivery-address` | Delivery address selected on the cart |
| POST | `/api/checkout/delivery-address` | Select a delivery address from the address book (`addressId`) |
| GET, POST, PUT | `/api/account/delivery-address` | List, add or change addresses in the address book |
| DELETE | `/api/account/delivery-address/{addressId}` | Delete an address |
| GET | `/api/configuration/shipping-address` | Countries, titles and regions for the address form |
| GET | `/api/checkout/payment-methods-configuration` | Payment methods and Adyen Web settings. Optional `shopperCountryCode` |
| GET | `/api/checkout/disclaimer-configuration` | Pay-later disclaimer. Optional `shopperCountryCode` |
| POST | `/api/checkout/place-order` | Send the payment data; returns the order number or an action |
| POST | `/api/checkout/additional-details` | Send the result of an action |
| POST | `/api/checkout/payment-canceled` | Restore the cart after the shopper canceled |
| GET, POST | `/api/checkout/authorise-3d-adyen-response` | Return URL for redirects and 3D Secure; redirects to the confirmation page |
| POST | `/api/checkout/get-payment-status` | Payment status; the body is the order code |
| POST | `/api/checkout/get-order-code` | Order code for an order GUID (guest checkout) |
| POST | `/api/checkout/translations` | Localized texts for a list of message keys |
| POST | `/api/giftcard/balance` | Check a gift card balance |
| POST | `/api/orders/partial-payment` | Create the Adyen order that tracks a gift card partial payment |
| GET | `/api/checkout/donations/context` | Adyen Giving campaigns for the order just placed; `204` when Giving is off or unavailable |
| POST | `/api/checkout/donations/donate` | Make a donation |

## Other endpoints

| Method | URL | Purpose |
|---|---|---|
| POST | `https://<your-host>/adyenv6notificationv2/adyen/v6/notification/<baseSiteId>/json` | Adyen webhooks, secured by basic authentication and HMAC instead of OAuth ([Webhooks and Order Management](Webhooks-and-Order-Management#webhook-endpoints)) |
| POST | `https://<your-host>/adyenv6subscription/adyen/v6/tokenization/<baseSiteId>` | Adyen tokenization webhooks (`adyenv6subscription` only) |
| POST | `https://<your-host>/occ/v2/subscription-billing/webhooks/<baseSiteId>/<platform>` | Billing-platform webhooks; `<platform>` is `RECURLY` or `CHARGEBEE`. No OAuth; each connector checks the platform's signature or credentials |
| GET | `/occ/v2/{baseSiteId}/users/{userId}/adyen/subscriptions` | The shopper's subscriptions grouped by billing platform. `404` when no connector is loaded |
| POST | `/occ/v2/{baseSiteId}/users/{userId}/adyen/subscriptions/{code}/cancel` | Cancel at the end of the paid period (query parameter `platform`) |
| POST | `/occ/v2/{baseSiteId}/users/{userId}/adyen/subscriptions/{code}/payment-method` | Point billing at another stored payment method of the shopper |
| POST | `/occ/v2/{baseSiteId}/users/{userId}/adyen/subscriptions/{code}/payment-method/enrollment` | Address of the billing platform's page for adding a payment method (query parameter `platform`) |

The subscription endpoints belong to `adyensubscriptionconnector`. The three actions accept only `ROLE_CUSTOMERGROUP` and `ROLE_CUSTOMERMANAGERGROUP`; the read also accepts `ROLE_CLIENT` and `ROLE_TRUSTED_CLIENT`. Details are in [Subscription Billing](Subscription-Billing).

## Request and response bodies

The payment endpoints pass Adyen Checkout API v71 objects through. The body of `place-order` wraps an Adyen `PaymentRequest` together with the billing address, the flag `useAdyenDeliveryAddress` and, for gift cards, the `partialPaymentId`. The body of `additional-details` is an Adyen `PaymentDetailsRequest`. Responses contain the Adyen result and, when the shopper has to act, the Adyen `action` with `executeAction` set. See the [Adyen Checkout API reference](https://docs.adyen.com/api-explorer/) for the fields. The remaining payloads are small JSON objects that follow the names in the tables above.
