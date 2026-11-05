This page lists the payment methods and checkout features that the plugin for SAP Commerce Cloud handles in a dedicated way, where each is available, and how to enable it.

Adyen Web renders the payment methods (Drop-in or Components). The shopper sees the methods enabled for your merchant account that Adyen returns from `/paymentMethods` for the cart amount, currency, country and locale. Request additional methods in the Customer Area (see [Adyen payment methods](https://docs.adyen.com/payment-methods)).

The three storefront variants:

- **Accelerator storefront**: JSP checkout from `adyenv6b2ccheckoutaddon`, using Adyen Web Components.
- **React checkout**: the `adyencheckoutaddonspa` single-page checkout running in the Accelerator storefront, backed by `adyencheckoutaddonapi`, using the Drop-in.
- **Composable Storefront (Spartacus)**: `@adyen/adyen-spartacus` backed by `adyenocc`, using the Drop-in.

Subscription billing is covered on [Subscription Billing](Subscription-Billing).

## Supported payment methods

Three settings shape the list without code:

- `adyen.payment-methods.allowed` and `adyen.payment-methods.excluded` (`local.properties`, comma-separated method types such as `klarna,ideal`) are sent to Adyen as `allowedPaymentMethods` and `blockedPaymentMethods`. They apply to the React checkout and the Composable Storefront only.
- **Payment method name override config** (`adyenPaymentMethodNameConfig`, section Configuration) replaces a method's display name per language, keyed by the method type (for example `ideal`). It applies everywhere.
- **Allowed Credit Card Types** (`adyenAllowedCards`) restricts the card brands, which must also be enabled in the Customer Area.

Legend: ✓ = dedicated handling in the plugin, **Drop-in** = shown by the Drop-in with Adyen's defaults, no plugin-specific code, — = not supported.

| Method | Accelerator | React | Composable | Notes |
|---|---|---|---|---|
| Cards, stored cards | ✓ | ✓ | ✓ | [Cards](#cards-and-3d-secure-2), [stored cards](#stored-payment-methods-and-tokenization) |
| Apple Pay, Google Pay | ✓ | Drop-in | ✓ | Express buttons in Accelerator and Composable |
| PayPal | ✓ | Drop-in | ✓ | Express buttons; live mode needs the merchant ID in the Accelerator storefront |
| Amazon Pay | ✓ | — | — | [Setup](#wallet-and-method-specific-setup) |
| Klarna, Ratepay, Afterpay, Affirm, Clearpay, PayBright | ✓ | Drop-in | Drop-in | The plugin builds the invoice lines; [disclaimer](#pay-later-disclaimer) everywhere |
| Boleto | ✓ | Drop-in | Drop-in | Accelerator: needs **Enable Boleto**, delivery country BR, currency BRL |
| Pix | ✓ | Drop-in | Drop-in | Accelerator shows a QR code |
| Konbini | ✓ | ✓ | ✓ | [Voucher payments](#voucher-payments) |
| SEPA Direct Debit, iDEAL, EPS, Online Banking (PL, IN) | ✓ | Drop-in | Drop-in | Accelerator has dedicated issuer and IBAN forms |
| Gift cards | ✓ | ✓ | ✓ | [Gift cards](#gift-cards-and-partial-payments) |
| Other redirect and wallet methods (MB WAY, BLIK, Bizum, UPI, Twint, Swish, Trustly, ...) | ✓ | Drop-in | Drop-in | Accelerator uses the matching component or Redirect |

## Feature availability

| Feature | Accelerator | React | Composable |
|---|---|---|---|
| 3D Secure 2 | ✓ | ✓ | ✓ |
| Stored cards at checkout (one-click) | ✓ | ✓ | ✓ |
| Stored cards page in My Account | ✓ | — | ✓ |
| Add a card in My Account (zero-auth) | ✓ | — | ✓ |
| Remove a stored card | ✓ | — | ✓ |
| Express checkout (Apple Pay, Google Pay, PayPal) | ✓ | — | ✓ |
| Gift cards | ✓ (full amount only) | ✓ | ✓ |
| Partial payments (gift card plus another method) | — | ✓ | ✓ |
| Installments (BR, MX, JP) | — | ✓ | ✓ |
| Pay-later disclaimer | ✓ | ✓ | ✓ |
| Adyen Giving | ✓ | ✓ | — |
| Payment retry link | — | ✓ | — |
| Device fingerprint and risk data | ✓ | ✓ | ✓ |
| Konbini | ✓ | ✓ | ✓ |
| Point of sale | — | — | — |

The React checkout covers the checkout steps and the order confirmation page only; features on product, cart and My Account pages show — in its column.

## Cards and 3D Secure 2

- **3D Secure 2**: set `is3DS2allowed=true` in `local.properties`. The plugin then sends `channel=Web` and the shopper's browser data with card and stored-card payments, which native 3DS2 needs. Without it the value is `false`.
- **Card holder name**: required by default. Set `adyen.card.holderName.required=false` to make it optional.
- **Click to Pay**: **Click to Pay locale** (`clickToPayLocale`, for example `en_US`) is applied by the React checkout and the Composable Storefront.
- **L2/L3 enhanced data** (US merchants): **L2/L3 Enhanced Data Support** (`l2L3ESDEnabled`, Advanced Settings) applies only to the brands and countries listed in `adyen.l2l3eds.supported.brands` and `adyen.l2l3eds.supported.countries` (comma-separated, empty by default).

### Installments

Installments for BR, MX and JP are configured in the **Installment Settings** section (`adyenInstallmentConfigs`): one **Adyen Installment Configuration** per country with **Enabled**, **Installment Options** (for example `1,3,6,9,12`) and **Installment Plans** (`regular`, `revolving`, `bonus`). The cart's delivery country picks the configuration.

## Stored payment methods and tokenization

**Recurring contract type** (`adyenRecurringContractMode`, Account Settings, default `ONECLICK`) decides when a card payment leaves a token at Adyen.

| Mode | A token is stored |
|---|---|
| `NONE` | Never |
| `ONECLICK` | When a registered shopper ticks "remember my card" |
| `RECURRING` | Always |
| `ONECLICK_RECURRING` | Always |

- **Guests**: a token is stored for a guest only if **Enable Guest Checkout Tokenization** (`adyenGuestUserTokenization`, default off) is on. Guests never see the "remember" checkbox, so the setting matters only in the modes that store without asking.
- **At checkout**: registered shoppers see their stored cards and the "remember" checkbox when the mode is `ONECLICK` or `RECURRING`.
- **Request fields**: the plugin sends `storePaymentMethod`, `recurringProcessingModel` (`CardOnFile`, or `Subscription` for subscription carts) and `shopperInteraction` (`Ecommerce`; `ContAuth` for one-click payments in the Accelerator storefront), never the deprecated `enableOneClick` and `enableRecurring`.
- **CVC**: `adyenSkipCvcForOneClick` (Advanced Settings, shown under its attribute name, default off) hides the CVC field for stored cards. Only the React checkout applies it; the OCC response carries the value, but the Composable Storefront library ignores it.
- **My Account**: the Accelerator storefront serves `/my-account/stored-cards`; the Composable Storefront uses the OCC endpoints under `/{baseSiteId}/users/{userId}/adyen/stored-cards` (see [API Reference](API)). Both pages need CMS content; the add-on's `cms-content.impex` (for `electronicsContentCatalog`) and the library's `import/adyen-remove-stored-cards.impex` are templates.
- **Adding a card** in My Account runs a zero-value authorization (`/adyen/zero-auth`) and always stores the token; only cards are accepted.

## Express checkout

Express checkout puts Apple Pay, Google Pay and PayPal buttons on product and cart pages of the Accelerator storefront and the Composable Storefront, also for anonymous shoppers. The React checkout does not support it.

1. In the base store section Express Payments, set **Express payments configuration** (`expressPaymentConfig`): create the item and tick the wallets per page, for example **Google Pay Express Enabled On Cart**. All flags are off by default. The Amazon Pay flags have no effect: no storefront renders an Amazon Pay express button.
2. Create the zone delivery mode `adyen-express-checkout` with a price for every currency you sell in. Sample: `adyenv6core/resources/impex/projectdata-express-checkout-delivery-mode.impex`.
3. Place the CMS components. Accelerator storefront: `AdyenAccExpressCheckoutProductPageComponent` and `AdyenAccExpressCheckoutCartPageComponent` (sample: `adyenv6b2ccheckoutaddon/resources/impex/projectdata-cms-config.impex`). Composable Storefront: `AdyenSpaExpressCheckoutProductPageComponent` and `AdyenSpaExpressCheckoutCartPageComponent` (sample: the library's `import/adyen-payment-details.impex`).
4. Enable the wallets for your merchant account in the Customer Area.

## Gift cards and partial payments

Gift cards are offered when Adyen returns them in `/paymentMethods`. The Accelerator storefront treats each brand as a regular method for the full order amount, with no balance check or split payment. The React checkout and the Composable Storefront support partial payments through the Drop-in:

1. The Drop-in checks the balance (`POST /api/giftcard/balance` in the React checkout, `.../adyen/giftcard/balance` in OCC).
2. If the balance is lower than the total, it creates an Adyen order (`/api/orders/partial-payment`, `.../adyen/orders/partial-payment`). The plugin stores it as an `AdyenPartialPaymentOrder` with the balance, charged amount and remaining amount. See [API Reference](API) for the full paths.
3. The shopper pays the remaining amount with another method, and the SAP Commerce order is created when the full amount is covered. If that payment fails, the plugin cancels the Adyen order to release the gift card amount.

Existing installations must first widen the `orderData` column of `AdyenPartialPaymentOrder`, see [Upgrading](Upgrading#database-changes).

## Pay-later disclaimer

Buy now, pay later methods (Klarna, Ratepay, Afterpay, Affirm, Clearpay, PayBright) can show a legal notice. Configure it in the **Disclaimer Message Configuration** section of the base store:

- **Disclaimer Message** (`disclaimerMessage`) is localized. The default is `Caution! Borrowing money costs money!`.
- **Disclaimer Link** (`disclaimerLink`) is optional. When set, the notice ends with a "Learn more..." link.

The notice appears only for European countries (a built-in list), based on the billing country if the shopper uses a separate billing address and the delivery country otherwise. The message is taken in the shopper's language if it is an official language of the country, otherwise in the country's first official language that exists as a system language.

## Adyen Giving

Adyen Giving offers the shopper a donation on the order confirmation page, charged to the card used for the order with the donation token from the payment response.

1. Giving must be enabled for your Adyen account with an active campaign for the order currency. Without a campaign or a donation token the component stays hidden, without an error for the shopper.
2. Tick **Enable Adyen Giving** (`adyenGivingEnabled`, section Adyen Giving, default off) on the base store.
3. **Accelerator storefront only**: install `adyencheckoutaddonapi` too, because the confirmation page calls `/api/checkout/donations/*`. Point the `JspIncludeComponent` `OrderConfirmationThankMessageComponent` at the add-on's `checkoutConfirmationThankMessage.jsp` (see its `cms-content.impex`) and synchronize the catalog, or copy the `adyen-giving` block of that JSP into your own page.
4. The React checkout needs nothing more. The Composable Storefront has no Giving support: there is no OCC endpoint and no component.

The outcome arrives as a `DONATION` webhook. Only `adyenv6notificationv2` processes it: it records an `AdyenDonation` item (`completed` or `refused`) on the order.

## Voucher payments

Boleto, Konbini and Multibanco return `PresentToShopper`: the order is created as pending and completes with the late `AUTHORISATION` webhook, or goes to `PROCESSING_ERROR` if it does not arrive in time. How long the order waits is described in [Order process](Webhooks-and-Order-Management#order-process).

Konbini needs a phone number in the billing or delivery address.

## Wallet and method-specific setup

- **PayPal**: in the Accelerator storefront, **PayPal Merchant Id** (`adyenPaypalMerchantId`, Advanced Settings) is required in live mode. The React checkout and the Composable Storefront do not use the field.
- **Apple Pay and Google Pay**: nothing is configured in SAP Commerce; merchant identifiers come from the entries Adyen returns in `/paymentMethods`. Enable the wallets (and, for Apple Pay, register your domain) in the Customer Area. The plugin does not serve the Apple Pay domain verification file.
- **Amazon Pay** (Accelerator storefront only): fill the Amazon Pay section with **Amazon Public Key** (`amazonpayPublicKey`), **AmazonPay Environment** (`SANDBOX`, `LIVE`) and **AmazonPay Region** (`EU`, `NA`, `JP`). Install the private key as described in [Amazon Pay private key](Configuration#amazon-pay-private-key).

## Risk and fraud data

- **Accelerator storefront**: the payment pages load Adyen's device fingerprint script and send its value as `deviceFingerprint` with card and open-invoice payments. The CMS component `AdyenDataCollectionComponent` loads Adyen's `datacollection.js` and sends `riskData`; place it in a slot on every page (the sample `projectdata-cms-config.impex` uses `FooterSlot`).
- **React checkout**: the Drop-in runs with `risk.enabled` and `datacollection.js` is always loaded.
- **Composable Storefront**: the Drop-in runs with `risk.enabled`; the flex component `AdyenSpaDataCollectionComponent` (`import/adyen-data-collection.impex`) loads the script.

**Enable data collection** (`dataCollectionEnabled`, section Data Collection, default off) switches the two CMS components on. The fraud score from Adyen is stored on the order as `adyenRiskScore` ("Adyen risk score") and shown in the Backoffice order list.

## Payment retry link

If a redirect payment fails, the plugin creates an Adyen payment link (valid for 10 minutes). With `additionalPaymentRetry` (Advanced Settings, shown under its attribute name, default off) on, the React checkout sends the shopper to the order confirmation page with a "pay again" link. The Accelerator storefront does not use this flow. The Composable Storefront library shows no link and the flag redirects `adyenocc` to the confirmation page instead of the cart, so keep it off there.

## SAP Digital Payments

The extension `adyensapdigitalpayment` (with `adyensapdigitalpaymentbackoffice`) is the Adyen client for the SAP Digital Payments add-on (`cissapdigitalpayment`), with PSP code `ADYE` (`adyen.psp`). It is independent of the checkout above and is needed only if you route payments through that add-on.
