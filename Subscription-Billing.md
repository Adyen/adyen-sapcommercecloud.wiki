Subscription billing lets a shopper buy a subscription product with a card in the normal Adyen checkout. The plugin then creates the subscription in an external billing platform, which charges each renewal through its own Adyen gateway with the card token issued at checkout. Recurly and Chargebee are supported; [other platforms can be added](#adding-another-billing-platform).

This is not the `adyenv6subscription` extension, which integrates SAP Commerce Cloud's own subscription services (`subscriptionservices`) and places recurring orders from a daily cron job. It is unrelated and not covered here.

## How it works

```mermaid
sequenceDiagram
    participant S as Shopper
    participant C as SAP Commerce
    participant A as Adyen
    participant B as Billing platform
    S->>C: Pay for a cart with a subscription product
    C->>A: Payment request that stores the card
    A-->>C: Authorization result and AUTHORISATION webhook
    C->>B: Create customer, import Adyen token, create subscription
    B->>A: Renewal charge with the stored token
    B-->>C: Billing platform webhook (renewed, failed, canceled)
```

A product is a subscription product when it has a plan mapping ([step 3](#3-map-products-to-plans)). For such a cart the plugin forces the payment request to store the card with the `Subscription` recurring processing model, whatever the store's recurring contract setting. Only card payments (including saved cards) are accepted; other methods are refused before the shopper is charged.

The connector activates the subscription when Adyen confirms the authorization: after the order is placed from an `AUTHORISED` response, after a 3D Secure or redirect payment completes, and on the `AUTHORISATION` webhook. Activation is idempotent per order. A cron job retries transient failures; permanent ones are dead-lettered for an operator.

SAP Commerce creates no cart or order for renewals. A billing platform webhook only signals a change: the plugin reads the subscription back from the platform, so duplicate or out-of-order deliveries do no harm, and a job catches missed ones. Fully canceling an order cancels its subscription at the end of the paid period.

## Requirements

- **Extensions.** `adyensubscriptionconnector` (requires, among others, `adyenv6core`, `cms2` and `commercewebservices`) and `adyenrecurlyconnector` and/or `adyenchargebeeconnector`, chosen per base store. Add `adyensubscriptionb2caddon` for the Accelerator My Subscriptions page and `adyenv6backoffice`, without which the Backoffice platform picker is empty.
- **Working Adyen checkout and webhooks** ([Webhooks and Order Management](Webhooks-and-Order-Management)). The billing platform's webhook endpoint runs in the OCC web application (`/occ`), which must be deployed and reachable from the platform even with an Accelerator storefront only.
- **Token data from Adyen.** The payment response and the `AUTHORISATION` webhook must carry the additional data `tokenization.storedPaymentMethodId` and `networkTxReference` (enable the matching settings in the Customer Area, see [Installation](Installation)). Recurly needs both; Chargebee needs the token only.
- **Billing platform.** Its Adyen gateway configured with the base store's Adyen merchant account ([Configuration](Configuration)), and one plan (Recurly) or item price (Chargebee, Product Catalog 2.0) per subscription product. For Recurly, switch on the site features **Allow NTIDs in APIs** and **Enables Backfilling External Tokens**.
- **Products.** No special product type. A cart holds one subscription product with quantity 1; only logged-in customers get a subscription. The shopper pays the SAP Commerce price at checkout; renewals are priced by the plan on the platform, because the plugin sends only plan, currency and quantity.

## Set up

### 1. Install the extensions

Add the extensions to `localextensions.xml`, build, and run a system update with essential data ([Installation](Installation); for an existing system [Upgrading](Upgrading#adding-an-extension-to-an-existing-installation)). It creates the item types and three [cron jobs](#background-jobs).

### 2. Configure the base store

In Backoffice open **Base Commerce > Base Store**, then the store's **Subscription Billing** tab. If it is missing, reset the Backoffice configuration (F4).

1. In **Recurly Config** or **Chargebee Config**, create the configuration (`RecurlyConfig` or `ChargebeeConfig`) and fill in the fields below.
2. In **Subscription Platform**, set **Active Billing Platform** to `RECURLY` or `CHARGEBEE`. The save is refused, naming the problem, if the connector is not loaded or a setting is missing.
3. In **Duplicate Subscription Check**, review the [rule](#duplicate-subscription-prevention).

| Field | Recurly | Chargebee |
|---|---|---|
| Site | API base URL, for example `https://v3.recurly.com` (HTTPS only) | Site name: the `<site>` in `<site>.chargebee.com` |
| Subscription API Key (encrypted) | Private API key | API key |
| Gateway Account ID | Gateway code of the Adyen gateway | ID of the Adyen gateway account |
| Adyen Gateway Merchant Account | Must equal the store's Adyen merchant account, or tokens are not imported | Same |
| Webhook secret | Webhook Signing Key (encrypted) | Webhook Username and Webhook Password (encrypted) |

Recurly also has switches, off by default. **External Ntid Feature Enabled** must be on; it and **Wallet Enabled** must match the Recurly site settings. **Payment Method Change Enabled** (needs Wallet) and **Hosted Account Management Enabled** (needs **Hosted Pages Host**) enable [card features](#my-subscriptions).

### 3. Map products to plans

A product without a mapping is sold as an ordinary product, without warning. Create mappings under **System > Adyen Subscription Billing > Recurly Plan Mappings** (or **Chargebee Plan Mappings**), or import them with ImpEx:

```text
INSERT_UPDATE RecurlyPlanMapping;productCode[unique=true];baseStore(uid)[unique=true];planCode;planFamily
;MY_PRODUCT;electronics;my-plan-code;
```

Chargebee uses `ChargebeePlanMapping` with `itemPriceId`. A row without a base store is the default for all stores; a store's own row wins.

### 4. Configure the billing-platform webhook

Register this endpoint in the billing platform for each base site. `<platform>` is `RECURLY` or `CHARGEBEE`. The endpoint is HTTPS-only and takes no OAuth token; each connector authenticates the request itself.

```text
https://<your-host>/occ/v2/subscription-billing/webhooks/<baseSiteId>/<platform>
```

| | Recurly | Chargebee |
|---|---|---|
| Authentication | `recurly-signature` header, HMAC-SHA256 with the signing key, 300 s timestamp tolerance | HTTP Basic with the user name and password from the base store |
| Events to send | `subscription` (all lifecycle events), `payment` (succeeded, failed), `charge_invoice` (paid, past_due, failed), `invoice` (past_due) | `subscription_started`, `_activated`, `_reactivated`, `_changed`, `_cancellation_scheduled`, `_scheduled_cancellation_removed`, `_cancelled`, `_paused`, `_resumed` (and `_with_backdating` variants), `payment_succeeded`, `payment_failed` |

The endpoint answers `200` (accepted, duplicate, ignored or dead-lettered), `400` (rejected), `404` (unknown platform or base site) or `503` (temporary failure; the platform redelivers).

The connector overrides the OCC bean `defaultBaseSiteMatchingFilter` to exempt `subscription-billing`. If your extension overrides it too, keep that exclusion, or the webhook fails with "Base site subscription-billing doesn't exist".

### 5. Add the My Subscriptions page

**Accelerator storefront.** Install the add-on into the storefront as well as listing it in `localextensions.xml`; otherwise `/my-account/subscriptions` returns 404 and nothing is logged.

```bash
ant addoninstall -Daddonnames="adyensubscriptionb2caddon" -DaddonStorefront.yacceleratorstorefront="<your-storefront>"
```

The core data and sample data import for B2C sites creates the CMS content (page, menu link, component). For an existing catalog, import `adyensubscriptionb2caddon/resources/adyensubscriptionb2caddon/import/contentCatalogs/template/cms-content.impex` in HAC after the system update, with `$contentCatalog=<your-content-catalog>` and `$addonExtensionName=adyensubscriptionb2caddon` defined at the top. The menu link shows only while a connector extension is loaded.

**Composable Storefront (Spartacus).** Import `AdyenMySubscriptionsModule` from the library ([Composable Storefront](Composable-Storefront)), then import `adyensubscriptionconnector/resources/adyensubscriptionconnector/import/spartacus/cms-content.impex` in HAC. It is not imported automatically and targets `electronics-spaContentCatalog`; change `$contentCatalog` for your site. It creates the `/my-account/subscriptions` page, the component and the menu link. The component calls the [subscription endpoints](API) of the OCC web application.

## Shopper features

### My Subscriptions

The Accelerator page and the Composable Storefront component offer the same features, with one section per billing platform. A subscription shows its product, state (active, will not renew, past due, ended), renewal or end date, order and payment method. A paid order that could not be set up is listed too.

| | Recurly | Chargebee |
|---|---|---|
| Cancel renewal | Always at the end of the paid period, no refund | Same |
| Change payment method | Only with Payment Method Change Enabled. Per subscription, optionally for the shopper's others too. A method already on Recurly, or (with External Ntid Feature Enabled) a card saved in Adyen | Always, for all the shopper's subscriptions on the site. A card saved in Adyen |
| Add a card on the platform's page | With Hosted Account Management Enabled; replaces the primary billing info | Not offered |

### Duplicate-subscription prevention

The plugin stops customers from buying a subscription they already hold, and enforces one subscription product with quantity 1 per cart.

- **Cart.** Adding, changing or validating entries removes or corrects an offending entry and shows a message.
- **Payment.** Before Adyen is called (also before a gift card order and for PayPal express) the payment is refused with `subscriptionAlreadyOwned`, `subscriptionLimitPerCart` or `subscriptionQuantityLimit`. The check reads the customer's local records (re-reading from the platform any not confirmed in 15 minutes), recent orders, and the customer's subscription list on the platform. Platform calls are capped at 5 seconds; an unresponsive platform never refuses a purchase.
- **What blocks.** Any subscription that is not ended (including will not renew but still paid, paused and past due), and an order of the last 48 hours that has no subscription yet.

The rule is set per base store in **Duplicate Subscription Rule**:

| Value | A purchase is a duplicate when the customer already holds… |
|---|---|
| `DISABLED` | Nothing is checked |
| `SAME_PRODUCT` (default) | The same product |
| `SAME_PLAN` | The same plan, via any product |
| `SAME_PLAN_FAMILY` | A plan with the same `planFamily` (no family: the plan itself) |

Subscriptions count across base stores; guest carts get only the cart limits. The Accelerator storefront, React checkout and Composable Storefront all enforce the rule.

## Background jobs

| Cron job | Purpose | Default schedule |
|---|---|---|
| `subscriptionActivationRetryCronJob` | Retries transient activation failures, up to 5 attempts with 1, 4, 16 and 64 minutes of backoff, then marks them `DEAD_LETTER` | Every 5 minutes |
| `subscriptionReconciliationCronJob` | Re-reads up to 100 subscriptions per run that were not confirmed for 60 minutes, and past-due ones | Every 15 minutes |
| `subscriptionBillingRetentionCronJob` | Deletes finished webhook events and activation attempts after 30 days (180 days when they carry an error or dead letter) | Daily at 03:30 |

Tune them with the `adyen.subscription.*` properties (see `adyensubscriptionconnector/project.properties`).

## Monitoring and failure handling

Every webhook delivery is stored once by the platform's event ID, so a redelivery is not applied twice. A failed delivery returns an error and is redelivered up to 5 attempts; then it is dead-lettered and answered with `200`.

In Backoffice open **System > Adyen Subscription Billing**:

| Node | Check for |
|---|---|
| Activation Attempts | `DEAD_LETTER`: the shopper paid and has no subscription; it is not retried. `FAILED`: waiting for a retry. Read `lastError` |
| Webhook Events, Webhook Applications | `FAILED` or `DEAD_LETTER` deliveries and their payload; `SKIPPED_UNKNOWN_SUBSCRIPTION` with a `lastError`: an expected subscription never appeared |

Logs are logfmt (`key=value`) under the logger `com.adyen.commerce.connector`. Grep for `event=subscription_activation`, `webhook_dispatched` and `DEAD LETTER:` (logged at `ERROR`).

## Limitations

- Checkout does not stop a guest from buying a subscription product; activation then refuses the order and dead-letters it after the guest was charged.
- The plugin does not mark the first period as paid. Chargebee subscriptions start immediately and Recurly ones at least 5 minutes after the order; test how each plan bills its first cycle.
- Shoppers cannot pause a subscription or change its plan or quantity. A cancellation (by the shopper or by canceling the order) takes effect at the end of the paid period with no refund instruction. Canceling an order while the platform is down is not retried. There is no Backoffice cancel action.
- The Accelerator page supports B2C sites only. The My Subscriptions texts ship in English only.

## Adding another billing platform

Create an extension that requires `adyensubscriptionconnector` and `adyenv6core`; the Recurly and Chargebee extensions are the reference.

1. Implement `com.adyen.commerce.connector.spi.SubscriptionBillingConnector` (customer, token import, plan resolution, subscription create, fetch, update, cancel and webhook parsing are required; payment method change, hosted pages, pause and listings are optional) and declare it as a Spring bean. The registry discovers connectors by type.
2. In `items.xml`, add your code to the `BillingPlatform` enum (`dynamic="true"`, `autocreate="false"`), a config type extending `AdyenSubscriptionConfig` with a `BaseStore` attribute, and a plan-mapping type.
3. Register a `BillingPlatformReadinessCheck` through a list merge directive on the `readinessChecks` of `activeBillingPlatformValidateInterceptor`, and add Backoffice sections to the `hmc.adyen.subscriptionBilling` tab.
4. `parseWebhook` must authenticate the request and return a `NormalizedBillingEvent`, or `null` to ignore the event. The shared endpoint then serves `.../webhooks/<baseSiteId>/<your-enum-code>`.
5. `resolvePlan` must throw `PlanNotMappedException` for a product that is not a subscription product; the bean `subscriptionProductRule` relies on it.
