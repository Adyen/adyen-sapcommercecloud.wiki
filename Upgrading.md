How to upgrade the Adyen plugin for SAP Commerce Cloud, add an extension to a running installation, and what changes from 13.5.x to 13.6.0. For a new installation see [Installation](Installation).

## Before you upgrade

- Read the [release notes](https://github.com/Adyen/adyen-sapcommercecloud/releases) of every release between your version and the target; if you skip releases, apply their manual steps too.
- Back up the database and media and rehearse on a non-production environment. Keep customizations in your own extension: edits inside the plugin folder are lost.
- Plan a maintenance window: the build needs the server stopped, and the database changes and system update should run without orders.

## Upgrade procedure

1. Stop the server, delete the plugin folder (older guides used `bin/custom/adyen-hybris`) and copy the new release in its place. If you rename the folder, update the paths in `localextensions.xml`.
2. Compare `config/localextensions.xml` with the release's extension list: add extensions you want ([adding an extension](#adding-an-extension-to-an-existing-installation)), remove those that no longer exist. Check `local.properties` overrides against the release notes.
3. Re-run `ant addoninstall` for every add-on you use (`adyenv6b2ccheckoutaddon`, `adyencheckoutaddonapi`, `adyencheckoutaddonspa`, `adyensubscriptionb2caddon`). It regenerates each add-on's `project.properties` for your storefront.

   ```bash
   cd bin/platform && . ./setantenv.sh
   ant addoninstall -Daddonnames="adyenv6b2ccheckoutaddon,adyencheckoutaddonapi" -DaddonStorefront.yacceleratorstorefront="<your-storefront>"
   ```

4. React checkout only: run `npm install && npm run build-prod` in `adyencheckoutaddonspa/acceleratoraddon/web/webroot/_ui/responsive/common/js/adyen-checkout`, then delete `node_modules` ([Installation](Installation)).
5. Run `ant clean all` in `bin/platform`.
6. Apply the manual database changes of the release, server still stopped: a system update never changes the type of an existing column. For 13.6.0 see [Database changes](#database-changes).
7. Start the server. In the Administration Console (HAC, **Platform > Update**) select **Update running system**, **Recommended (essential) data** and **Localize types**. Select project data only for a new extension or when the release notes ask; it overwrites your edits to the same items (cron schedules, `adyen-order-process`).
8. Reset the Backoffice configuration. A HAC update does so by default (`backoffice.cockpitng.reseteverything.enabled=true`); otherwise press F4 in Backoffice and run **Reset Everything**.
9. Update the Composable Storefront (Spartacus) library if you use it ([Composable Storefront](Composable-Storefront)), after the backend.
10. Smoke test: a 3D Secure card order, its webhook ([Webhooks and Order Management](Webhooks-and-Order-Management)), capture and refund, and the features you use.

## Adding an extension to an existing installation

1. Add the extension, and those its `extensioninfo.xml` requires, to `config/localextensions.xml`: `<extension dir="${HYBRIS_BIN_DIR}/custom/adyen-sapcommercecloud/<extension-name>"/>`. For an add-on (it has an `acceleratoraddon` folder) run `ant addoninstall`. Run `ant clean all` with the server stopped.
2. Start the server and run the system update with **Localize types**. Essential data runs automatically; add the extension's project data if it ships `projectdata-*.impex` files.
3. Reset the Backoffice configuration if the extension adds some, import the CMS content it needs, then [configure](Configuration) it.

| Extension | Extra steps |
|---|---|
| `adyencheckoutaddonspa` | Build the bundle first. Install `adyencheckoutaddonapi` too: it serves the `/api/*` endpoints the bundle calls. |
| `adyenv6notification`, `adyenv6notificationv2` | Set the webhook credentials on the base store and register the URL in the Customer Area. |
| `adyensubscriptionconnector` | Needs `commercewebservices`; also install `adyenv6backoffice`. Essential data creates three cron jobs (every update resets their schedules) and sets an empty duplicate-subscription rule of existing base stores to `SAME_PRODUCT`. The Composable Storefront My Subscriptions page is imported by hand ([Composable Storefront](Composable-Storefront)). |
| `adyenrecurlyconnector`, `adyenchargebeeconnector` | Need `adyensubscriptionconnector`. Configure base store and billing-platform webhook ([Subscription Billing](Subscription-Billing)). |
| `adyensubscriptionb2caddon` | A system update does not create the My Subscriptions page (the storefront's initial-data import does). Import the add-on's `import/contentCatalogs/template/cms-content.impex` in the HAC, with `$contentCatalog=<your-content-catalog-id>` and `$addonExtensionName=adyensubscriptionb2caddon` defined above its content. |

## Upgrading from 13.5.x to 13.6.0

SAP Commerce 2211-jdk21, adyen-java-api-library 42.0.1 and Checkout API v71 are unchanged. If you come from 13.5.0: 13.5.1 already rejects webhooks for a base store without HMAC key unless `adyenAllowEmptyHMACKey` is on (keep it off in production).

### New extensions

All four are optional and only for selling subscriptions ([Subscription Billing](Subscription-Billing)); the payment extensions do not depend on them. The adapters and the add-on require `adyensubscriptionconnector`. No extension was removed or renamed.

- `adyensubscriptionconnector`: billing-platform-neutral core (jobs, webhook and shopper endpoints).
- `adyenrecurlyconnector`, `adyenchargebeeconnector`: Recurly and Chargebee adapters.
- `adyensubscriptionb2caddon`: My Subscriptions page in the Accelerator storefront.

### Database changes

The system update creates the new item types `AdyenDonation` and `AdyenStoredCardAuthorisation`, new attributes on `BaseStore`, `Order` and `PaymentInfo`, an index on `AdyenNotification` (slow to build on a large table) and the types of any new extension.

**Two existing columns need a manual `ALTER`:**

| Table | Column (attribute) | New type |
|---|---|---|
| `AdyenPartialPaymentOrder` | `p_orderdata` (`orderData`) | long text |
| `BaseStore` | `p_adyennotificationpassword` (`adyenNotificationPassword`) | 1,024-character string |

Both are 255-character strings. Adyen's `orderData` token for gift cards is longer, so partial payments fail with a data truncation error. The password is stored encrypted and needs more room than clear text (`adyenAPIKey` and `adyenClientKey` already use `VARCHAR(1024)`). New databases already have the new types.

**Check the current type first** in `information_schema.columns` (Oracle: `user_tab_columns`; SAP HANA: `sys.table_columns`): look at the data type and length of both columns. Apply the change if `p_orderdata` is 255 characters long or the password column is shorter than 1024.

**Apply the change** after a backup. Add your `db.tableprefix` if set; on MySQL on Linux table names are case-sensitive (see `SHOW TABLES`).

```sql
-- HSQLDB (development)
ALTER TABLE AdyenPartialPaymentOrder ALTER COLUMN p_orderdata LONGVARCHAR;
ALTER TABLE BaseStore ALTER COLUMN p_adyennotificationpassword VARCHAR(1024);

-- MySQL
ALTER TABLE AdyenPartialPaymentOrder MODIFY COLUMN p_orderdata TEXT;
ALTER TABLE BaseStore MODIFY COLUMN p_adyennotificationpassword VARCHAR(1024);

-- SQL Server
ALTER TABLE AdyenPartialPaymentOrder ALTER COLUMN p_orderdata NVARCHAR(MAX) NULL;
ALTER TABLE BaseStore ALTER COLUMN p_adyennotificationpassword NVARCHAR(1024) NULL;

-- PostgreSQL
ALTER TABLE adyenpartialpaymentorder ALTER COLUMN p_orderdata TYPE TEXT;
ALTER TABLE basestore ALTER COLUMN p_adyennotificationpassword TYPE VARCHAR(1024);

-- Oracle
ALTER TABLE AdyenPartialPaymentOrder ADD (p_orderdata_new CLOB);
UPDATE AdyenPartialPaymentOrder SET p_orderdata_new = p_orderdata;
ALTER TABLE AdyenPartialPaymentOrder DROP COLUMN p_orderdata;
ALTER TABLE AdyenPartialPaymentOrder RENAME COLUMN p_orderdata_new TO p_orderdata;
ALTER TABLE BaseStore MODIFY (p_adyennotificationpassword VARCHAR2(1024 CHAR));

-- SAP HANA
ALTER TABLE AdyenPartialPaymentOrder ADD (p_orderdata_new NCLOB);
UPDATE AdyenPartialPaymentOrder SET p_orderdata_new = p_orderdata;
ALTER TABLE AdyenPartialPaymentOrder DROP (p_orderdata);
RENAME COLUMN AdyenPartialPaymentOrder.p_orderdata_new TO p_orderdata;
ALTER TABLE BaseStore ALTER (p_adyennotificationpassword NVARCHAR(1024));
```

The item definition names the deprecated `TEXT` for SQL Server; `NVARCHAR(MAX)` is the platform's type for other long strings. SQL Server and SAP HANA keep their Unicode types for the password. Test on a copy first.

### Behavior changes

- **Stored payment methods.** Card payments send `storePaymentMethod`, `recurringProcessingModel` (`CardOnFile`, `Subscription` for a subscription cart) and `shopperInteraction`, never the deprecated `enableRecurring` and `enableOneClick`. `RECURRING` and `ONECLICK_RECURRING` always store the card, `ONECLICK` only when the shopper asks, `NONE` never.
- **Guest checkout.** A guest's card is stored only if **Enable Guest Checkout Tokenization** (`adyenGuestUserTokenization`, off by default) is on. Before, a guest in `RECURRING` mode was tokenized regardless.
- **React checkout.** The base store setting `adyenSkipCvcForOneClick` now hides CVC for stored cards only; a new card always asks for it.
- **Voucher payments** (`PresentToShopper`: Konbini, Boleto, Multibanco). Orders used to end in `PROCESSING_ERROR` after the 60-minute wait. They now wait for the `AUTHORISATION` webhook until the voucher expiry plus `adyen.voucher.pending.grace.period` (`PT6H`), or `adyen.voucher.pending.fallback.max.wait` (`P3D`) after order creation if the expiry is unknown, capped by `adyen.voucher.pending.max.wait` (`P30D`).

### Changes that affect custom code

No Spring bean id or alias was removed.

- `RecurringContractHelper`: both `getRecurringContractType(...)` methods are gone and the constructor is private; use `applyRecurringContract` or `shouldStorePaymentMethod`. `AdyenwebcommonsConstants.PAYMENT_NOT_SUPPORTED` is now `RecurringContractHelper.PAYMENT_METHOD_NOT_SUPPORTED`.
- `CreditCardPaymentHandler`: `updateForCreditCard` and `updateForDebitCard` lost the `RecurringContractMode` parameter and `handleRecurringContract` is removed. Set `storePaymentMethod` in custom handlers, not the deprecated flags (Adyen rejects both together).
- `AdyenOrderService.updatePaymentInfo`: the abstract method takes `AbstractOrderModel`; the `OrderModel` overload is a deprecated forwarding default the plugin no longer calls, so override the other.
- `AdyenCheckoutApiFacade.updatePartialPaymentAfterAuthorization` lost `newPspReference`. `AdyenCheckoutFacade` gained `getReactCheckoutConfig(String)` and `getDisclaimerConfiguration(String)` (relevant if you implement it yourself).
- `AdyenCheckPendingOrderAction` extends `AbstractWaitableAction` and can return `WAIT`. Order process definitions you copied need `<transition name="WAIT" to="waitForAdyenPendingPayment"/>` on `checkPendingOrder`. With Order Management the definition `adyen-order-process` lives in the database and takes precedence over the XML: re-import `adyenv6ordermanagement/resources/impex/projectdata-dynamic-business-process-order.impex` (with your `$storeUid`), which contains the transition, or add it to your stored definition.
- The exception handlers of `/api/*` and OCC return JSON strings (`ResponseEntity<String>`), `ErrorResponse` has an optional `linkPath`, and the configuration controller methods take an optional `shopperCountryCode` ([API Reference](API)).

### Frontend changes

- **Adyen Web:** 6.40.1 in the Accelerator storefront (loaded from the Adyen CDN, unchanged); `^6.46.0` in the React checkout, so rebuild the bundle.
- **Subresource Integrity:** the Accelerator storefront now checks the Adyen Web script against its SRI hash, as it already did for the stylesheet. If you override `adyenLibrary.tag` or load another Adyen Web version, update `jsHashVersion` and `cssHashVersion` with it, or the browser blocks the files.
- **Composable Storefront library 1.6.0**, for plugin 13.6.0: peer dependency `@adyen/adyen-web` `^6.46.0`. `AdyenCheckoutModule` now registers an HTTP interceptor and a root listener: import it in the root module, not a lazy-loaded one.
- If you override add-on templates, merge `alternativeMethod.tag` (new attributes `openInvoiceMethods`, `disclaimerMessage`, `disclaimerLink`), `selectPaymentMethodPage.jsp`, `adyen_billingaddress.js` and the new `checkoutConfirmationThankMessage.jsp`.

### After the upgrade

- Check the **Adyen Configuration** tab of the base store in Backoffice (after the reset in procedure step 8): **Adyen Giving** and **Disclaimer Message Configuration** (pay-later disclaimer text and link) are new sections.
- Adyen Giving in the Accelerator storefront needs `adyencheckoutaddonapi`, which serves the `/api/checkout/donations/*` calls of the widget. Point the CMS `JspIncludeComponent` `OrderConfirmationThankMessageComponent` of your catalog at `/WEB-INF/views/addons/adyenv6b2ccheckoutaddon/responsive/pages/checkout/checkoutConfirmationThankMessage.jsp`, synchronize the catalog, and enable giving on the base store ([Payment Methods and Features](Payment-Methods-and-Features)).
- With subscription billing, configure the base store and register the billing-platform webhook URL ([Subscription Billing](Subscription-Billing)), and import the My Subscriptions content (table above).

## Upgrading from older versions

Upgrade through each intermediate release and apply its manual steps. Releases before 13.4.0_jdk21 target SAP Commerce 2105 or later with `javax.*`; the 2211-jdk21 line (Spring 6, Java 21) starts with 13.4.0_jdk21, and custom code must use `jakarta.*` from there on.
