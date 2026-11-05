This page walks through a fresh installation of the Adyen plugin on SAP Commerce Cloud, from preparing your Adyen account to your first test payment, and ends with a go-live checklist. If the plugin is already installed, follow [Upgrading](Upgrading) instead.

## Before you begin

You need:

- **SAP Commerce 2211-jdk21** (Java 21, Spring 6).
- The standard extensions the Adyen extensions require, which a regular B2C Accelerator installation contains: `payment`, `ordermanagementfacades`, `acceleratorfacades`, `commercefacades`, `basecommerce`, `ticketsystem`, `addonsupport`, `backoffice`, `customersupportbackoffice`, `webservicescommons`, `acceleratorstorefrontcommons`, `commercewebservices`, and `yacceleratorfulfilmentprocess` or `warehousing` (order process). The optional `adyenv6subscription` also needs `subscriptionservices`, and the SAP Digital Payments extensions need `cissapdigitalpayment`.
- An Adyen test account with Customer Area access, and Node.js with npm for the React checkout (the project pins no Node.js version).

## Step 1: Prepare your Adyen account

1. **Merchant account.** Note the name of your test merchant account.
2. **API credential.** In the Customer Area, open **Developers > API credentials** and create or open a web service user. Copy its **API key** and **client key**, and add every storefront origin (for example `https://<your-host>`) as an allowed origin. The credential needs access to the Checkout API operations the plugin calls: payments, payment methods, modifications (capture, cancel, refund), stored payment methods, payment links, orders (partial payments) and donations. See [API credentials](https://docs.adyen.com/development-resources/api-credentials/).
3. **Payment methods.** In **Settings > Payment methods**, enable the methods you offer, including every card brand you allow in the base store.
4. **Capture delay.** Keep it consistent with the base store setting **Immediate capture flow** ([Step 7](#step-7-configure-the-base-store)).
5. **Additional data.** The plugin saves card summary, BIN, authorization code, AVS result, expiry date, cardholder name, 3D Secure flags, stored payment method ID and network transaction reference on the order's payment info, but only if Adyen returns them. Enable them under **Developers > Additional data** (and in the webhook's additional settings).

## Step 2: Add the extensions

Download the 13.6.0 release from [GitHub Releases](https://github.com/Adyen/adyen-sapcommercecloud/releases) and unpack it into `hybris/bin/custom/adyen-sapcommercecloud`. Adjust the paths below if you use another folder name.

| Scenario | Extensions |
|---|---|
| Always | `adyenv6core`, `adyenwebcommons`, `adyenv6backoffice`, one notification extension, one order process extension |
| Accelerator storefront | add `adyenv6b2ccheckoutaddon` |
| Accelerator storefront with React checkout | add `adyencheckoutaddonapi`, `adyencheckoutaddonspa` |
| Composable Storefront (Spartacus) via OCC | add `adyenocc` |

The Accelerator checkout and the React checkout are alternatives; the base store's checkout flow group selects the one that runs ([Step 9](#step-9-connect-your-storefront)).

**Notification extension.** Use `adyenv6notificationv2`: it processes each webhook as it arrives and publishes an event that drives the order process. `adyenv6notification` is the older variant, which only stores notifications and relies on the deprecated cron job `adyenProcessNotificationCronJob`. Install one of the two, not both.

**Order process extension.** Use `adyenv6fulfilmentprocess` with the standard Accelerator fulfilment process (`yacceleratorfulfilmentprocess`), or `adyenv6ordermanagement` with Order Management (`warehousing`). Both replace the same `orderProcessDefinitionResource` bean alias, so use exactly one.

**Optional extensions**

| Extension | Purpose |
|---|---|
| `adyensubscriptionconnector`, `adyenrecurlyconnector`, `adyenchargebeeconnector`, `adyensubscriptionb2caddon` | Subscription billing and My Subscriptions, see [Subscription Billing](Subscription-Billing) |
| `adyenv6subscription` | Recurring orders for SAP Commerce subscription products |
| `adyensapdigitalpayment`, `adyensapdigitalpaymentbackoffice` | Adyen as payment service provider for SAP Digital Payments |

[Architecture](Architecture) describes every extension.

Add the extensions to `config/localextensions.xml`. This is the block for the Accelerator storefront:

```xml
<extension dir="${HYBRIS_BIN_DIR}/custom/adyen-sapcommercecloud/adyenv6core"/>
<extension dir="${HYBRIS_BIN_DIR}/custom/adyen-sapcommercecloud/adyenwebcommons"/>
<extension dir="${HYBRIS_BIN_DIR}/custom/adyen-sapcommercecloud/adyenv6backoffice"/>
<extension dir="${HYBRIS_BIN_DIR}/custom/adyen-sapcommercecloud/adyenv6notificationv2"/>
<extension dir="${HYBRIS_BIN_DIR}/custom/adyen-sapcommercecloud/adyenv6fulfilmentprocess"/>
<extension dir="${HYBRIS_BIN_DIR}/custom/adyen-sapcommercecloud/adyenv6b2ccheckoutaddon"/>
```

For the other scenarios, change the block as follows:

- **React checkout:** replace `adyenv6b2ccheckoutaddon` with the two lines `adyencheckoutaddonapi` and `adyencheckoutaddonspa`.
- **Composable Storefront:** replace `adyenv6b2ccheckoutaddon` with `adyenocc`.
- **Order Management:** replace `adyenv6fulfilmentprocess` with `adyenv6ordermanagement`.

## Step 3: Configure local.properties

Add this to `config/local.properties`:

```properties
# Send browser data with card payments, for 3-D Secure 2
is3DS2allowed=true
```

Without it, the plugin does not add the browser data to card payment requests.

**Accelerator storefront and React checkout.** Exclude the Adyen return URLs from the storefront's CSRF check by appending two patterns to `csrf.allowed.url.patterns`:

```properties
csrf.allowed.url.patterns=<current value>,/[^/]+(/[^?]*)+(adyen-response)$,/adyen(/[^?]*)+$
```

A value in `local.properties` replaces the storefront's own, so copy the current effective value (HAC > Platform > Configuration) and append the patterns. They match the redirect and 3D Secure return URLs and the `/adyen/...` endpoints of the Accelerator checkout.

**Composable Storefront.** Redirect payments return through the OCC `adyen/redirect` endpoint to your storefront. Set both addresses (the defaults point to `localhost`):

```properties
adyen.spartacus.baseurl=https://<your-storefront-host>/
webroot.commercewebservices.https=https://<your-api-host>/occ
```

`adyen.spartacus.baseurl` must end with `/`. All other properties are optional, see [Configuration](Configuration#localproperties-settings).

## Step 4: Install the add-ons

This step applies to the Accelerator storefront and the React checkout. The add-ons are `adyenv6b2ccheckoutaddon`, `adyencheckoutaddonapi`, `adyencheckoutaddonspa` and `adyensubscriptionb2caddon`.

```bash
cd hybris/bin/platform
. ./setantenv.sh

# Accelerator storefront
ant addoninstall -Daddonnames="adyenv6b2ccheckoutaddon" -DaddonStorefront.yacceleratorstorefront="yacceleratorstorefront"

# React checkout
ant addoninstall -Daddonnames="adyencheckoutaddonapi,adyencheckoutaddonspa" -DaddonStorefront.yacceleratorstorefront="yacceleratorstorefront"
```

Keep the property name `addonStorefront.yacceleratorstorefront` (it names the storefront template) and replace its value with your own storefront extension, comma-separated if you have several. Add `adyensubscriptionb2caddon` to `addonnames` for My Subscriptions.

The add-ons and the storefront must already be in `localextensions.xml`, otherwise the command fails. It adds the add-ons as required extensions to your storefront's `extensioninfo.xml` and regenerates their `project.properties` from `project.properties.template`.

## Step 5: Build the React checkout

Skip this step unless you use the React checkout. The bundle is not part of the release (the `build` folder is git-ignored), so build it before the SAP Commerce build in every environment.

```bash
cd hybris/bin/custom/adyen-sapcommercecloud/adyencheckoutaddonspa/acceleratoraddon/web/webroot/_ui/responsive/common/js/adyen-checkout
npm install
npm run build-prod
```

`npm run build` creates a development build. The add-on loads `build/static/js/main.js` and `build/static/css/main.css`. Delete `node_modules` afterwards, because the add-on build copies the whole `_ui` folder into the storefront.

## Step 6: Build and initialize or update the system

```bash
cd hybris/bin/platform
. ./setantenv.sh
ant clean all
```

Start the server, then in HAC > Platform run **Initialize** for a new system (this erases the database) or **Update** for an existing one, and select the project data of the Adyen extensions. They ship no essential data, except the subscription connector ([Subscription Billing](Subscription-Billing)). The add-ons' `import/` data (CMS pages and the checkout flow group of the `electronics` store) is imported automatically when you initialize with the Accelerator sample data.

| Extension | What the project data creates |
|---|---|
| `adyenv6core` | Agent group `adyenChargebackAgentGroup`; delivery mode `adyen-express-checkout`; cron job `adyenProcessNotificationCronJob` (only for `adyenv6notification`); demo currencies, prices and delivery costs for `electronics` |
| `adyenv6b2ccheckoutaddon` | Express checkout and data collection CMS components in `electronicsContentCatalog` |
| `adyenv6ordermanagement` | Process definitions `adyen-order-process` and `adyen-return-process` for `electronics` |

The files assume the Accelerator sample data (store `electronics`, zone `continentalEurope`); rows that refer to missing items fail. For your own stores, copy and adapt the files you need.

With `adyenv6ordermanagement`, set `submitOrderProcessCode` to `adyen-order-process` and `createReturnProcessCode` to `adyen-return-process` on your base store. Order Management usually keeps process definitions in the database, which take precedence over XML ones.

## Step 7: Configure the base store

In Backoffice, open **Base Commerce > Base Store**, select your store and open the **Adyen Configuration** tab. These settings are enough for a first test payment:

| Section | Setting | Value |
|---|---|---|
| Account Settings | Merchant account name | Your test merchant account |
| Account Settings | Adyen Test mode | Enabled (default) |
| Account Settings | Allowed Credit Card Types | The card brands to offer. With none selected, no card brand is shown. |
| Account Settings | Immediate capture flow | Enabled if your merchant account captures immediately, disabled for manual or delayed capture |
| API Configuration | Web Service User API Key | The API key from Step 1 |
| API Configuration | Web Service User Client Key | The client key from Step 1 |
| Notification Settings | Server Communication HTTP Basic username and password | Credentials you choose now and enter in the webhook in Step 8 |
| Notification Settings | Server Communication HMAC Key | The key Adyen generates for the webhook in Step 8 |

Leave **Allow empty HMAC Key** disabled.

The API key, client key and webhook password are stored encrypted with a default key unless you configure your own. Do that before you enter live credentials, see [Configuration](Configuration#how-secrets-are-stored). All other settings are in [Configuration](Configuration).

## Step 8: Set up webhooks

Create a standard webhook in the Customer Area with HTTP Basic authentication and HMAC signature, pointing to the notification extension:

```text
https://<your-host>/adyenv6notificationv2/adyen/v6/notification/<baseSiteId>/json
```

`<baseSiteId>` is the UID of the CMS site. Use the credentials from Step 7 and copy the generated HMAC key into the base store. The endpoint accepts a webhook only if both the Basic credentials and the HMAC signature are valid. The full procedure is in [Webhooks and Order Management](Webhooks-and-Order-Management#configure-the-webhook-in-the-customer-area).

## Step 9: Connect your storefront

**Accelerator storefront.** Point the base store at the Adyen checkout flow group. The checkout then runs through the Adyen steps under `/checkout/multi/adyen/...`.

```text
UPDATE BaseStore; uid[unique=true]; checkoutFlowGroup
; <yourBaseStoreUid>; adyenB2CResponsiveCheckoutGroup
```

Express checkout buttons and the data collection component are CMS components; see [Payment Methods and Features](Payment-Methods-and-Features).

**React checkout.** Use the group `adyenB2CReactCheckoutGroup` in the same statement. The React checkout calls the `/api/*` endpoints of `adyencheckoutaddonapi`.

**Composable Storefront.** Install and configure `@adyen/adyen-spartacus` in your storefront application, see [Composable Storefront](Composable-Storefront).

## Step 10: Test

1. Add a product to the cart and go through checkout.
2. Pay with a test card from the [Adyen test card numbers](https://docs.adyen.com/development-resources/test-cards-and-credentials/test-card-numbers). Use a card that triggers 3D Secure to test the challenge.
3. Pay with a redirect payment method enabled on your test account, for example iDEAL.
4. Check the order confirmation page and the order in Backoffice.
5. Check the webhook. The Customer Area shows the delivery status of each webhook, and SAP Commerce stores received webhooks as `AdyenNotification` items. Look for an `AUTHORISATION` entry for your order, for example in HAC:

   ```sql
   SELECT {pk}, {eventCode}, {pspReference}, {merchantReference}, {success} FROM {AdyenNotification} ORDER BY {creationtime} DESC
   ```

6. With asynchronous payment methods, the order stays in `PAYMENT_PENDING` until the `AUTHORISATION` webhook arrives; then the order process continues.

If something does not work, see [Troubleshooting](Troubleshooting).

## Go-live checklist

- [ ] Live API key and client key are in the base store (they differ from test), and the live credential allows your production storefront origin.
- [ ] **API Endpoint URL Prefix** is set to the prefix from the Customer Area (**Developers > API URLs**, see [live endpoints](https://docs.adyen.com/development-resources/live-endpoints/)). **Region** is set to India if your account is on the India data center.
- [ ] **Adyen Test mode** is disabled.
- [ ] A live webhook points to your production host with HTTP Basic authentication and HMAC; its HMAC key is in the base store and **Allow empty HMAC Key** is disabled.
- [ ] Payment methods and card brands are enabled on the live merchant account, and **Immediate capture flow** matches its capture delay.
- [ ] **PayPal Merchant Id** is set if you offer PayPal. For Amazon Pay, **AmazonPay Environment** is `LIVE` and the production keys are in place.
- [ ] Composable Storefront: `adyen.spartacus.baseurl` and `webroot.commercewebservices.https` point to production.
- [ ] Your content security policy and firewall allow `checkoutshopper-live.adyen.com` (`checkoutshopper-live-in.adyen.com` for India).
- [ ] You configured your own encryption key, and the `adyenv6core` demo data is not in production.
- [ ] You completed a low-amount live payment, captured it and refunded it.

For the account side, see Adyen's [go-live checklist](https://docs.adyen.com/online-payments/go-live-checklist/).
