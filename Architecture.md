The plugin is a set of SAP Commerce Cloud extensions built around one core extension, `adyenv6core`, which holds all payment logic. This page shows what each extension does, which ones a given storefront needs, how a payment flows end to end and where you can extend the plugin.

## Overview

```mermaid
flowchart LR
    Browser["Shopper browser (Adyen Web)"] --> Storefront["Storefront: Accelerator, React checkout or Composable Storefront (Spartacus)"]
    Browser -.->|"card fields, 3D Secure, redirects"| Adyen
    Storefront --> Integration
    subgraph Commerce["SAP Commerce Cloud"]
        Integration["Storefront integration: addon, /api or OCC"] --> Core["adyenv6core"]
        Notification["Notification extension"] --> Core
        Core --> Process["Order process"]
        Core --> Billing["Subscription connector (optional)"]
    end
    Core -->|"Checkout API v71"| Adyen
    Adyen -->|"webhooks"| Notification
    Billing <-->|"API and webhooks"| Platform["Billing platform (Recurly, Chargebee)"]
```

The storefront never calls the Adyen Checkout API directly. SAP Commerce makes every API call with the base store's credentials, and Adyen Web in the browser only renders the payment fields and runs the actions Adyen asks for. Adyen reports later events (capture, refund, asynchronous results) with webhooks.

## Extensions

All extensions are part of the plugin repository. Add the ones you need to `localextensions.xml` as described in [Installation](Installation).

| Extension | Purpose | Needed when |
|---|---|---|
| **Core** | | |
| `adyenv6core` | Adyen API clients, payment commands (capture, refund, cancel), facades, type-system extensions such as the Adyen base store settings, order-process actions and webhook processing | Always |
| `adyenwebcommons` | Request and response objects, validators and abstract controller bases shared by `adyenocc` and `adyencheckoutaddonapi` | Required by `adyenv6b2ccheckoutaddon`, `adyencheckoutaddonapi` and `adyenocc` |
| **Storefront integration** | | |
| `adyenv6b2ccheckoutaddon` | Accelerator storefront add-on: JSP checkout steps with Adyen Web Components, express checkout, stored cards page, data collection component | Accelerator storefront with the JSP checkout |
| `adyencheckoutaddonapi` | Accelerator storefront add-on that exposes the checkout as JSON endpoints under `/api` | React checkout or a custom frontend served by the storefront |
| `adyencheckoutaddonspa` | The React checkout: a single-page checkout (Adyen Web Drop-in) served as an Accelerator storefront page; the JavaScript bundle is built with npm | React checkout, together with `adyencheckoutaddonapi` |
| `adyenocc` | OCC v2 endpoints under `/occ/v2/{baseSiteId}/...`; requires `commercewebservices` | Composable Storefront or any other OCC client |
| **Notifications** | | |
| `adyenv6notificationv2` | Receives webhooks, stores them and processes them through events. Recommended | One of the two notification extensions is always needed |
| `adyenv6notification` | Legacy receiver: stores webhooks and processes them with the polling cron job `adyenProcessNotificationCronJob` | Only if you cannot use `adyenv6notificationv2` |
| **Order processing** | | |
| `adyenv6fulfilmentprocess` | Order process with the Adyen steps for storefronts based on `yacceleratorfulfilmentprocess` | Install exactly one of the two order-process extensions |
| `adyenv6ordermanagement` | Order process and return process (including Adyen refunds) for Order Management Services (`warehousing`) | Install exactly one of the two order-process extensions |
| **Backoffice** | | |
| `adyenv6backoffice` | The Adyen tab on the base store and the Capture and Cancel actions on orders | Recommended for every installation |
| `adyensapdigitalpaymentbackoffice` | Backoffice actions for SAP Digital Payments: register card, authorization and capture, show card and authorization information | With `adyensapdigitalpayment` |
| **Subscription billing** | | |
| `adyensubscriptionconnector` | Connects subscription products to an external billing platform: activates the subscription after payment, reconciles, and provides the billing-platform webhook and My Subscriptions endpoints | Subscriptions billed by Recurly or Chargebee |
| `adyenrecurlyconnector` | Recurly implementation of the connector | Recurly, together with `adyensubscriptionconnector` |
| `adyenchargebeeconnector` | Chargebee implementation of the connector | Chargebee, together with `adyensubscriptionconnector` |
| `adyensubscriptionb2caddon` | My Subscriptions page for the Accelerator storefront | Accelerator storefront with subscription billing |
| **Other integrations** | | |
| `adyenv6subscription` | Recurring orders for SAP `subscriptionservices` subscriptions: cron job `subscriptionCronJob` creates repeat orders with the stored token, and a tokenization webhook records the token | Subscriptions managed in SAP Commerce, not in a billing platform |
| `adyensapdigitalpayment` | Registers Adyen cards, authorizations and captures with SAP Digital Payments (`cissapdigitalpayment`) | SAP Digital Payments |
| **Examples (`examples/`)** | | |
| `adyenmultiplemerchantexample` | Selects the merchant account by the country of the delivery address | Reference for [multiple merchant accounts](Configuration) |
| `adyenv6consignmentpartialcaptureexample` | Splits the order into consignments and captures each consignment separately | Reference for partial capture; requires `adyenv6ordermanagement` |

`adyenv6fulfilmentprocess` and `adyenv6ordermanagement` both replace the `orderProcessDefinitionResource` with a process named `order-process`, so they exclude each other. See [Order process](Webhooks-and-Order-Management#order-process).

## Storefront integration options

The Adyen payment logic is the same for all three options. They differ in how the frontend reaches SAP Commerce.

| Storefront | Extensions (besides core, notification, order process, Backoffice) | Frontend to SAP Commerce | Adyen Web |
|---|---|---|---|
| Accelerator storefront, JSP checkout | `adyenv6b2ccheckoutaddon` | Server-rendered pages and storefront controllers under `/checkout/multi/adyen/` | Components, loaded from the Adyen CDN |
| Accelerator storefront, React checkout | `adyencheckoutaddonapi`, `adyencheckoutaddonspa` | JSON endpoints under `/api` in the storefront web application, authenticated by the storefront session and a CSRF token | Drop-in, bundled in the React build |
| Composable Storefront (Spartacus) | `adyenocc` and the `@adyen/adyen-spartacus` library | OCC v2 REST with OAuth 2 tokens | Drop-in, peer dependency of the library |

- The Accelerator add-ons are installed into your storefront with `ant addoninstall`, and `adyenocc` adds its controllers to the `commercewebservices` web application. The plugin has no storefront of its own.
- The React checkout bundle is not built by `ant`. Build it with npm before you build the platform ([Installation](Installation)).
- Feature availability per storefront is in [Payment Methods and Features](Payment-Methods-and-Features). The library is described in [Composable Storefront](Composable-Storefront), the endpoints in the [API Reference](API).

## Payment flow

A typical card or redirect payment looks like this.

```mermaid
sequenceDiagram
    participant B as Shopper browser (Adyen Web)
    participant S as SAP Commerce
    participant A as Adyen
    B->>S: Get checkout configuration
    S->>A: /paymentMethods
    A-->>S: Available payment methods
    S-->>B: Payment methods, client key, environment
    B->>S: Place order with payment data
    S->>A: /payments
    A-->>S: Result code, and an action if needed
    alt Authorized
        S->>S: Convert cart to order, record authorization
        S-->>B: Order number
    else Action required (3D Secure 2, redirect, voucher)
        S->>S: Convert cart to order, status PAYMENT_PENDING
        S-->>B: Order number and action
        B->>A: Shopper completes the action
        B->>S: Additional details or redirect return
        S->>A: /payments/details
        A-->>S: Result
        S->>S: Record result, wake the order process
        S-->>B: Order confirmation
    else Refused
        S-->>B: Error, cart unchanged
    end
    A->>S: Webhook (AUTHORISATION, CAPTURE, REFUND, ...)
    S->>S: Record the result, wake the order process
```

- **The order is created after the first Adyen response, not before.** For an authorized payment the cart is converted to an order only once `/payments` returns `Authorised`. When the shopper still has to act, the order is created at once with status `PAYMENT_PENDING` and the cart is replaced by an empty one; if the shopper cancels, the cart is restored from that order.
- **The order process starts when the order is created** and waits at defined steps for payment events. The next page describes the steps.
- **A payment refused by `/payments` creates no order** and leaves the cart unchanged; a part already paid with a gift card is released. A pending order whose action later fails is set to `CANCELLED`.
- **Redirect methods** return to the plugin through a return URL (OCC: `/occ/v2/{baseSiteId}/adyen/redirect`, React checkout: `/api/checkout/authorise-3d-adyen-response`), which calls `/payments/details` and sends the shopper to the confirmation page.

## How webhooks drive the order

The plugin applies the immediate result of `/payments` and `/payments/details` itself. Webhooks are the authoritative notice for everything that happens later or without the shopper: authorization of asynchronous methods (bank transfers, vouchers, a shopper who closes the browser), capture, cancellation, refund, chargeback and donations. Each webhook is stored and turned into an event that creates payment transaction entries and wakes the waiting order process. An `AUTHORISATION` webhook for a payment the plugin has already recorded is ignored. Endpoints, credentials and event codes are on [Webhooks and Order Management](Webhooks-and-Order-Management).

## Extension points

Merchants override the plugin with standard SAP Commerce mechanisms: replace a bean alias, add to a Spring list with a `ListMergeDirective`, or implement an interface and declare a bean. Helper methods in `adyenv6core` and `adyenwebcommons` are `protected` so that subclasses can override them.

| Extension point | What you change | How |
|---|---|---|
| `adyenMerchantStrategy` (`AdyenMerchantAccountStrategy`) | Which merchant account a transaction uses | Replace the alias; see `adyenmultiplemerchantexample` |
| `adyenPaymentAuthorisationGuards` (`PaymentAuthorisationGuard`) | Refuse a payment before anything is sent to Adyen | Add your guard to the list with a `ListMergeDirective` |
| `AdyenPaymentRequestDecorator` | Add or change fields of the `/payments` request | Declare a bean implementing the interface; every such bean is applied |
| `adyenCheckoutFacade`, `adyenCheckoutApiFacade` | Checkout logic shared by all storefronts | Replace the alias with a subclass |
| `adyenNotificationService` and the `*NotificationEventListener` beans | How each webhook event changes transactions and orders | Replace the alias or the listener bean |
| Order-process actions such as `adyenCheckAuthorizationAction`, and `orderProcessDefinitionResource` | Steps and timeouts of the order process | Replace the action alias or supply your own process definition |
| Controller bases in `adyenwebcommons` (`PlaceOrderControllerBase`, `RedirectControllerBase`, `GiftCardControllerBase`) | Your own OCC or `/api` controllers | Extend the base class |
| `SubscriptionBillingConnector` | Support for another billing platform | See [Subscription Billing](Subscription-Billing) |
