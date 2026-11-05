Common problems, their cause and the fix, grouped by area. If your problem is not listed, check the SAP Commerce console log and the webhook delivery log in the Customer Area, then [open an issue](https://github.com/Adyen/adyen-sapcommercecloud/issues).

## Installation and Backoffice

| Symptom | Cause | Fix |
|---|---|---|
| Adyen settings or the **Subscription Billing** tab are missing on the base store | Backoffice still uses its cached configuration, or `adyenv6backoffice` is not installed | Install `adyenv6backoffice`, then reset Backoffice (F4, reset everything) |
| React checkout page is blank | The React bundle was never built; it is not part of the release | Build it as in [Installation](Installation#step-5-build-the-react-checkout), then run `ant` again |
| Returning from 3D Secure or a redirect fails with a CSRF error (Accelerator storefront, React checkout) | `csrf.allowed.url.patterns` in `local.properties` replaced the storefront's value instead of extending it | Copy the effective value from HAC and append the Adyen patterns ([Installation](Installation#step-3-configure-localproperties)) |
| Orders do not follow the Adyen steps, or changes to `order-process.xml` have no effect | An active `DynamicProcessDefinition` with the same code in the database takes precedence, or both order-process extensions are installed | Check the `DynamicProcessDefinition` items in Backoffice and install only one order-process extension ([Order process](Webhooks-and-Order-Management#order-process)) |

## Checkout

| Symptom | Cause | Fix |
|---|---|---|
| No card brands in the card form | **Allowed Credit Card Types** is empty, or the brand is not enabled for the merchant account | Select the brands on the base store and enable them in the Customer Area |
| Adyen Web does not load; the browser console reports an invalid client key or origin | The client key belongs to another environment, or the storefront origin is not an allowed origin of the API credential | Use the client key of the same environment as **Adyen Test mode** and add the origin in the Customer Area |
| Express checkout buttons are missing | The wallet flags in **Express payments configuration** are off, the CMS component is not in a slot, or the delivery mode `adyen-express-checkout` is missing (log: "Delivery mode for Adyen express checkout not configured") | Fix each point as in [Express checkout](Payment-Methods-and-Features#express-checkout) |
| PayPal is missing in live mode (Accelerator storefront) | **PayPal Merchant Id** is empty | Enter your PayPal merchant ID on the base store |
| A gift card partial payment fails; the log shows `string data, right truncation` | The `orderData` column of `AdyenPartialPaymentOrder` is too short; a system update does not widen existing columns | Run the `ALTER` statement in [Upgrading](Upgrading#database-changes) |
| The donation component never appears | Giving is off on the base store, there is no Adyen Giving campaign for the order currency, or (Accelerator storefront) `adyencheckoutaddonapi` is missing or the thank-you component does not use the add-on's JSP | See [Adyen Giving](Payment-Methods-and-Features#adyen-giving); the component hides itself without an error |

## Webhooks and orders

| Symptom | Cause | Fix |
|---|---|---|
| The Customer Area delivery log shows `[not-accepted]` with HTTP 200 | The Basic credentials or the HMAC key differ from the base store of that base site, or the HMAC key is empty | Enter the same values on both sides and keep **Allow empty HMAC Key** off ([webhook setup](Webhooks-and-Order-Management#configure-the-webhook-in-the-customer-area)) |
| The webhook answers HTTP 404 or 405 | The URL lacks the context path of the notification extension | Use `https://<your-host>/adyenv6notificationv2/adyen/v6/notification/<baseSiteId>/json` |
| The webhook answers HTTP 500 | `<baseSiteId>` in the URL is not a base site UID, or the base store has no webhook user name or password | Use the UID of the base site, for example `electronics`, and set the webhook credentials on the base store |
| An order goes to `PROCESSING_ERROR` about 60 minutes after it was placed | The `AUTHORISATION` webhook never arrived or was rejected, so the order has no payment transaction | Fix the webhook setup; voucher payments wait longer by design ([Order process](Webhooks-and-Order-Management#order-process)) |
| Orders are never captured, or Adyen rejects a capture | The `CAPTURE` event is not enabled on the webhook, or **Immediate capture flow** does not match the capture delay of the merchant account | Enable the event and align the two settings ([Capture](Webhooks-and-Order-Management#capture)) |
| Konbini is refused at checkout | No phone number in the billing or delivery address | Make the phone number mandatory in your address form |

## Composable Storefront

| Symptom | Cause | Fix |
|---|---|---|
| After 3D Secure or a redirect the shopper lands on `localhost` or a wrong host | `adyen.spartacus.baseurl` or `webroot.commercewebservices.https` still has its default | Set both; the first one needs a trailing `/` ([Backend prerequisites](Composable-Storefront#backend-prerequisites)) |
| The browser reports CORS errors on OCC calls | The storefront origin is not in `corsfilter.commercewebservices.allowedOrigins` | Add the origin |
| The order confirmation page stays pending, then shows a timeout | The payment status stays `waiting` because no webhook was processed | Check the webhook setup and the notification extension |
| `NullInjectorError` for an Adyen service | The library modules are not imported in the root injector | Import them as described in [Set up the storefront](Composable-Storefront#set-up-the-storefront) |

## Subscription billing

| Symptom | Cause | Fix |
|---|---|---|
| The shopper paid but has no subscription | The activation attempt is in `DEAD_LETTER`, for example because Adyen returned no network transaction ID (Recurly), the merchant accounts differ, or it was a guest order | Read `lastError` under **System > Adyen Subscription Billing > Activation Attempts**; dead letters are not retried |
| The billing platform reports failed webhook deliveries | `400`: wrong signature, credentials or missing secret. `404`: wrong `<baseSiteId>` or `<platform>` in the URL | Fix the secret on the base store or the URL ([webhook setup](Subscription-Billing#4-configure-the-billing-platform-webhook)) |
| **Active Billing Platform** cannot be saved | The connector extension is not loaded, a setting is missing, or the gateway merchant account differs from the store's merchant account | Complete the Recurly or Chargebee configuration; the error message names the problem |
| `/my-account/subscriptions` returns 404 (Accelerator storefront) | `ant addoninstall` was not run for `adyensubscriptionb2caddon`, or no connector extension is loaded | Install the add-on and a connector ([My Subscriptions](Subscription-Billing#5-add-the-my-subscriptions-page)) |
