The plugin is configured in two places: Adyen settings on each base store in Backoffice, and a small set of properties in `local.properties`. This page lists both. For the first setup, follow [Installation](Installation).

## Base store settings

The Adyen settings are attributes of the base store, so each base store has its own account, credentials and options. In Backoffice, open **Base Commerce > Base Store**, select the store and open the **Adyen Configuration** tab. Its sections are Account Settings, Adyen Giving, API Configuration, Notification Settings, Express Payments, Click to Pay, Amazon Pay, Advanced Settings, Installment Settings, Data Collection, Configuration and Disclaimer Message Configuration. The tables below group the settings by purpose and give the Backoffice label and the attribute. Settings marked as secret are stored encrypted, see [How secrets are stored](#how-secrets-are-stored).

### Account and environment

| Setting | Attribute | Description | Default |
|---|---|---|---|
| Merchant account name | `adyenMerchantAccount` | The Adyen merchant account used for payments | empty |
| Adyen Merchant Config | `adyenMerchantConfig` | List of further merchant accounts (type `WEB`) for custom account selection. Ignored by the default strategy, see [Multiple merchant accounts](#multiple-merchant-accounts) | empty |
| Adyen Test mode | `adyenTestMode` | Selected: test environment. Cleared: live environment | selected |
| Region | `adyenRegion` | Region of the live data center (`EU`, `US`, `AU`, `IN`). Only `IN` changes behavior: Adyen Web uses the India live environment (`checkoutshopper-live-in.adyen.com`). Server-side API calls use **API Endpoint URL Prefix** | not set |
| API Endpoint URL Prefix | `adyenAPIEndpointPrefix` | Your company-specific live endpoint prefix from the Customer Area (**Developers > API URLs**). Live only | empty |
| Web Service User API Key | `adyenAPIKey` | API key of the web service user. Secret | empty |
| Web Service User Client Key | `adyenClientKey` | Client key used by Adyen Web in the browser. Secret | empty |

### Checkout behavior

| Setting | Attribute | Description | Default |
|---|---|---|---|
| Immediate capture flow | `adyenImmediateCapture` | Selected: Adyen captures automatically and SAP Commerce sends no capture request. Cleared: SAP Commerce sends the capture request when the order process takes payment (for payment methods that support manual capture). Must match the capture delay of the merchant account | cleared |
| Allowed Credit Card Types | `adyenAllowedCards` | Card brands offered in the card form. A brand is shown only if Adyen also returns it for the account, and with none selected no card brand is shown | none |
| `additionalPaymentRetry` | `additionalPaymentRetry` | After a failed redirect payment, creates an Adyen payment link and sends the shopper to the order confirmation page to retry, instead of back to the cart. Applies to the React checkout and the OCC `adyen/redirect` endpoint | cleared |
| `adyenSkipCvcForOneClick` | `adyenSkipCvcForOneClick` | Hides the CVC field for stored cards in the React checkout | cleared |
| Installment Configurations | `adyenInstallmentConfigs` | One installment configuration per country (`BR`, `MX`, `JP`): enabled flag, installment options, plans, which amounts and plans to show, supported currencies | empty |
| L2/L3 Enhanced Data Support | `l2L3ESDEnabled` | Sends Level 2/3 enhanced scheme data for US Mastercard and Visa transactions. Also needs the properties `adyen.l2l3eds.supported.brands` and `adyen.l2l3eds.supported.countries` | cleared |
| Enable data collection | `dataCollectionEnabled` | Enables Adyen's collection of shopper interaction data on storefront pages | cleared |
| Payment method name override config | `adyenPaymentMethodNameConfig` | Maps a payment method type to a display name per language | empty |

The two attributes shown under their attribute name have no localized label in Backoffice.

### Stored payment methods and tokenization

| Setting | Attribute | Description | Default |
|---|---|---|---|
| Recurring contract type | `adyenRecurringContractMode` | `NONE`: cards are not stored. `ONECLICK`: stored when the shopper agrees. `RECURRING` and `ONECLICK_RECURRING`: always stored | `ONECLICK` |
| Enable Guest Checkout Tokenization | `adyenGuestUserTokenization` | Allows storing the cards of guest shoppers (otherwise only registered customers' cards are stored) | cleared |

### Webhooks

| Setting | Attribute | Description | Default |
|---|---|---|---|
| Server Communication HTTP Basic username | `adyenNotificationUsername` | Basic authentication user of the webhook | empty |
| Server Communication HTTP Basic password | `adyenNotificationPassword` | Basic authentication password of the webhook. Secret | empty |
| Server Communication HMAC Key | `adyenNotificationHMACKey` | HMAC key of the webhook. Not encrypted | empty |
| Allow empty HMAC Key | `adyenAllowEmptyHMACKey` | Accepts webhooks while no HMAC key is set. Insecure, keep cleared in production | cleared |

A webhook is accepted only if both the Basic credentials and the HMAC signature are valid. See [Webhooks and Order Management](Webhooks-and-Order-Management).

### Express checkout

| Setting | Attribute | Description | Default |
|---|---|---|---|
| Express payments configuration | `expressPaymentConfig` | Reference to an `ExpressPaymentConfig` item with eight flags: Google Pay, Apple Pay, PayPal and Amazon Pay, each on the cart page and on the product page | none |

### Payment-method-specific settings

| Setting | Attribute | Description | Default |
|---|---|---|---|
| PayPal Merchant Id | `adyenPaypalMerchantId` | Your PayPal merchant ID. Required for live | empty |
| Enable Boleto | `adyenBoleto` | Offers Boleto when the delivery country is Brazil and the currency is BRL | cleared |
| Click to Pay locale | `clickToPayLocale` | Locale of the Click to Pay component, for example `en_US` | empty |
| Amazon Public Key | `amazonpayPublicKey` | Public key ID from the Amazon Pay seller dashboard | empty |
| AmazonPay Environment | `amazonpayEnvironment` | `SANDBOX` or `LIVE` | not set |
| AmazonPay Region | `amazonpayRegion` | `EU`, `NA` or `JP` | not set |

The Amazon Pay private key is not a base store setting, see [Amazon Pay private key](#amazon-pay-private-key).

### Pay-later disclaimer and Adyen Giving

| Setting | Attribute | Description | Default |
|---|---|---|---|
| Disclaimer Message | `disclaimerMessage` | Localized text shown at checkout for pay-later payment methods when the billing country (or the delivery country, without a separate billing address) is a European country | `Caution! Borrowing money costs money!` |
| Disclaimer Link | `disclaimerLink` | Link to the disclaimer page | empty |
| Enable Adyen Giving | `adyenGivingEnabled` | Shows the donation widget on the order confirmation page | cleared |

The subscription billing settings of the base store are described in [Subscription Billing](Subscription-Billing).

### How secrets are stored

The API key, client key and webhook password are encrypted attributes. SAP Commerce encrypts them with transparent attribute encryption and the key file set by `symmetric.key.file.default`. Unless you configure your own, the platform uses a default key that is part of every SAP Commerce distribution.

To use your own key:

1. Copy `default-128-bit-aes-key.hybris` from `bin/platform/ext/core/resources/security` to `config/security`.
2. Key files are protected by `symmetric.key.master.password`. If you change it, do so before you generate your key.
3. In HAC, open **Maintenance > Encryption Keys**, tab **Generation**, and generate an AES key into `config/security`.
4. Set these properties in `local.properties` and restart:

   ```properties
   symmetric.key.file.1=default-128-bit-aes-key.hybris
   symmetric.key.file.2=<your-key-file>.hybris
   symmetric.key.file.default=2
   ```

5. In HAC, open **Maintenance > Encryption Keys**, tab **Migration**, to re-encrypt the values stored with the default key.

Do this before you enter live credentials. A value can only be decrypted with the key that encrypted it, so keep the key files when you copy a database to another environment. Backoffice masks these fields. The HMAC key and the webhook user name are not encrypted.

## local.properties settings

Changes to `local.properties` take effect after a restart. Apart from the properties set during [installation](Installation#step-3-configure-localproperties), all of these are optional.

### Checkout

| Property | Default | Description |
|---|---|---|
| `is3DS2allowed` | not set (`false`) | When `true`, card payment requests carry the browser data and channel needed for 3D Secure 2. Set it to `true` |
| `adyen.card.holderName.required` | not set (`true`) | Whether the cardholder name is required in the card form of all storefront options |
| `adyen.payment-methods.allowed` | not set | Comma-separated payment method types to offer, sent to Adyen as `allowedPaymentMethods`. React checkout and Composable Storefront |
| `adyen.payment-methods.excluded` | not set | Comma-separated payment method types to hide, sent to Adyen as `blockedPaymentMethods`. React checkout and Composable Storefront |
| `adyen.checkout.shopperIpHeader` | not set | Name of the request header that carries the shopper's IP address. If not set, the plugin checks `X-Real-IP`, `CF-Connecting-IP`, `True-Client-IP`, `Fastly-Client-IP` and `X-Forwarded-For`, then uses the remote address. Set it when a proxy or CDN uses another header |
| `adyen.l2l3eds.supported.brands` | not set | Comma-separated card brands, for example `visa,mc`, for which L2/L3 data is sent. Needed with `l2L3ESDEnabled` |
| `adyen.l2l3eds.supported.countries` | not set | Comma-separated ISO codes of delivery countries for which L2/L3 data is sent, for example `US`. Needed with `l2L3ESDEnabled` |

### Composable Storefront

| Property | Default | Description |
|---|---|---|
| `adyen.spartacus.baseurl` | `http://localhost:4200/` | Address of the storefront, with trailing `/`. After a redirect payment the shopper returns to `<baseurl><baseSiteId>/<language>/<currency>/adyen/redirect/<orderCode>` |
| `webroot.commercewebservices.https` | `https://localhost:9002/occ` | OCC root address. Used to build the return URL `<root>/v2/<baseSiteId>/adyen/redirect` that Adyen redirects to |

### Webhook processing and orders

| Property | Default | Description |
|---|---|---|
| `adyen.notification.chargeback.tickets.enabled` | `true` | Creates a customer support ticket when a chargeback webhook arrives. The order status becomes `CHARGEBACK` either way |
| `adyen.notification.chargeback.tickets.priority` | `Medium` | Ticket priority: `Low`, `Medium` or `High` |
| `adyen.notification.chargeback.tickets.category` | `Problem` | Ticket category: `Problem`, `Incident`, `Complaint`, `Fraud`, `Note` or `Enquiry` |
| `adyen.notification.chargeback.tickets.agentGroup` | `adyenChargebackAgentGroup` | UID of the agent group the ticket is assigned to |
| `adyen.voucher.pending.grace.period` | `PT6H` | How long an order waits for a voucher payment (such as Konbini) after the voucher expires |
| `adyen.voucher.pending.fallback.max.wait` | `P3D` | Maximum wait after order creation when the voucher's expiry is unknown |
| `adyen.voucher.pending.max.wait` | `P30D` | Upper limit for the wait after order creation |

The three voucher properties use ISO 8601 durations. The 60-minute wait for a pending payment is set in the order process, not in a property; see [Order process](Webhooks-and-Order-Management#order-process). For subscription billing properties (`adyen.subscription.*`), see [Subscription Billing](Subscription-Billing).

## Multiple merchant accounts

By default every payment of a base store uses the **Merchant account name** of that store. The account is chosen by the Spring bean `adyenMerchantStrategy`, an implementation of `com.adyen.v6.strategy.AdyenMerchantAccountStrategy`. To choose the account by your own rule, define your own bean and alias it as `adyenMerchantStrategy`.

The release includes an example in `examples/adyenmultiplemerchantexample` that chooses the account by delivery country:

1. Add the extension to `localextensions.xml` (it requires only `adyenv6core`):

   ```xml
   <extension dir="${HYBRIS_BIN_DIR}/custom/adyen-sapcommercecloud/examples/adyenmultiplemerchantexample"/>
   ```

2. Run `ant clean all` and a system update. The extension adds a required `country` attribute to `AdyenMerchantConfig`.
3. In Backoffice, under **Account Settings > Adyen Merchant Config**, add one entry per country with the merchant account name, the type `WEB` and the country.

`CountryAdyenMerchantAccountStrategy` reads the delivery country of the session cart and returns the matching `WEB` entry. If there is none, it falls back to **Merchant account name**.

Keep in mind:

- The example reads the session cart. Outside a storefront session, for example when an order process or Backoffice captures or refunds a payment, there is no delivery address and the base store's account is used. Adapt the strategy if you capture or refund through country-specific accounts.
- The base store has one API key, client key and set of webhook credentials. The API credential must have access to every merchant account, and the webhooks of all accounts must authenticate with the same Basic credentials and HMAC key.

## Amazon Pay private key

Amazon Pay needs a private key on the server, in addition to the public key ID, environment and region in the base store. It is used by the Accelerator checkout to read the Amazon Pay checkout session.

The plugin reads the key from the classpath file `certificates/amazonpay/Dummy.pem` of `adyenv6core`. Replace the content of `adyenv6core/resources/certificates/amazonpay/Dummy.pem` with your PEM private key and rebuild. Re-apply this after every upgrade, because the upgrade replaces the plugin folder, or override the bean `adyenAmazonPayIntegratorService` in your own extension to load the key from another location. Do not commit the key to a public repository.
