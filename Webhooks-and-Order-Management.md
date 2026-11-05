Adyen sends webhooks to SAP Commerce Cloud to report payment results and later events such as capture, refund and chargeback. They are the source of truth for payment status: the plugin stores each webhook and uses it to move the order process forward.

## Webhook endpoints

Each notification extension runs in its own web application, so its context path is part of the URL. The request is a `POST` with a JSON body.

| Extension | URL |
|---|---|
| `adyenv6notificationv2` (recommended) | `https://<your-host>/adyenv6notificationv2/adyen/v6/notification/<baseSiteId>/json` |
| `adyenv6notification` (legacy) | `https://<your-host>/adyenv6notification/adyen/v6/notification/<baseSiteId>/json` |

- `<baseSiteId>` is the UID of the base site, for example `electronics`. Create one webhook per base site: the credentials are read from the base store of that site. An unknown base site, or a base store without webhook user name and password, makes the request fail with HTTP 500.
- Adyen must reach the URL over HTTPS, so your proxy has to forward the context path.
- Use one URL only: Adyen calls whichever you configure, so installing both gives no benefit. The legacy extension handles fewer event codes and needs a cron job.

The `adyenv6subscription` extension has its own endpoint for Adyen tokenization webhooks (`recurring.token.created` and `recurring.token.alreadyExisting`): `https://<your-host>/adyenv6subscription/adyen/v6/tokenization/<baseSiteId>`. It uses the same credentials.

## Configure the webhook in the Customer Area

1. In the Customer Area, open **Developers > Webhooks** and create a **Standard webhook** for the merchant account of the base store. See [Adyen webhooks](https://docs.adyen.com/development-resources/webhooks/) for the current screens.
2. Set the **URL** to the endpoint above, with your base site UID.
3. Set the format to **JSON**. The plugin does not parse other formats.
4. Set a **user name and password** for basic authentication. Both are required.
5. Generate the **HMAC key** for the webhook and copy it.
6. Enable the events listed under [Supported event codes](#supported-event-codes).
7. Save and activate the webhook, then send a test notification. A correct setup answers `[accepted]`.

Enter the same values in Backoffice: **Base Commerce > Base Store**, select the store, open the **Adyen Configuration** tab and the **Notification Settings** section.

| Backoffice label | Attribute | Value |
|---|---|---|
| Server Communication HTTP Basic username | `adyenNotificationUsername` | User name from step 4 |
| Server Communication HTTP Basic password | `adyenNotificationPassword` | Password from step 4 |
| Server Communication HMAC Key | `adyenNotificationHMACKey` | HMAC key from step 5 |
| Allow empty HMAC Key | `adyenAllowEmptyHMACKey` | Leave off in production |

A webhook is accepted only if the basic-authentication credentials match and the HMAC signature of every notification item is valid. Without an HMAC key on the base store every webhook is rejected, unless **Allow empty HMAC Key** is on. That option is insecure because forged webhooks are then accepted. Other base store settings are in [Configuration](Configuration).

## How webhooks are processed

1. The extension parses the JSON body and authenticates it against the base store of `<baseSiteId>`.
2. It answers `[accepted]`, or `[not-accepted]` when parsing or authentication fails. Both use HTTP 200, so check the response body in the Customer Area delivery log, not only the status code.
3. `adyenv6notificationv2` saves each notification item as an `AdyenNotification` and publishes an event. The listener for the event code updates the payment transactions, wakes the order process and sets `processedAt`. Items with an unsupported event code are saved and ignored.
4. The legacy `adyenv6notification` saves `NotificationItem` records. The cron job `adyenProcessNotificationCronJob` processes them every five minutes. It is created by `adyenv6core/resources/impex/projectdata-notifications-cronjob.impex`.

If processing fails, the error is logged, `processedAt` stays empty and the answer is still `[accepted]`. Nothing reprocesses such items automatically. In Backoffice, open **Adyen Notification** and search for an empty `processedAt` to find them. An `AUTHORISATION` for a payment that is already recorded is ignored, and so is a `DONATION` that was already processed.

## Supported event codes

`adyenv6notificationv2` handles these event codes, so enable them in the Customer Area. Any other event code is accepted and ignored.

| Event code | Effect in SAP Commerce |
|---|---|
| `AUTHORISATION` | Success: records the authorization and wakes the order process. Failure: records a failed authorization, and the order process sets the status `PAYMENT_NOT_AUTHORIZED`. |
| `CAPTURE` | Adds a capture entry to the payment transaction and wakes the order process. A failed capture is stored as rejected, and the order process then reports a payment failure. |
| `CANCELLATION`, `CANCEL_OR_REFUND`, `OFFER_CLOSED` | Adds a cancellation entry (successful or failed) to the payment transaction. |
| `REFUND` | Adds a refund entry to the payment transaction and wakes the return process. |
| `CHARGEBACK` | Sets the order status to `CHARGEBACK`. When `adyen.notification.chargeback.tickets.enabled` is `true` (the default), it also creates a customer service ticket. |
| `DONATION` | Creates or updates the donation record of the order as completed or refused (Adyen Giving). |

The legacy `adyenv6notification` handles only `AUTHORISATION`, `CAPTURE`, `CANCEL_OR_REFUND`, `OFFER_CLOSED` and `REFUND`.

Chargeback tickets go to the agent group `adyenChargebackAgentGroup` (property `adyen.notification.chargeback.tickets.agentGroup`), created by `adyenv6core/resources/impex/projectdata-chargeback-ticket-usergroup.impex`. Without it the ticket is unassigned.

## Order process

Install exactly one order-process extension. Both define a process called `order-process` and replace the same bean, so they exclude each other.

| Extension | Use it with | Processes |
|---|---|---|
| `adyenv6fulfilmentprocess` | Storefronts based on `yacceleratorfulfilmentprocess` | `order-process` |
| `adyenv6ordermanagement` | Order Management Services (`warehousing`) | `order-process`, `return-process` |

`adyenv6ordermanagement` also ships impex files that create the dynamic process definitions `adyen-order-process` and `adyen-return-process` and set them on the base store `electronics`. Change `$storeUid` in the files before you import them.

The Adyen steps of the order process:

- `checkNewOrder` sends an order in status `PAYMENT_PENDING` to `waitForAdyenPendingPayment`, which ends on the process event `AdyenPaymentResult` or after the timeout.
- `checkPendingOrder` runs after that wait. An order that still has no payment transaction is set to `PROCESSING_ERROR`. Voucher payments (result code `PresentToShopper`, such as Konbini) keep waiting instead.
- `adyenCheckAuthorization` waits until the authorizations cover the order total.
- `takePayment` and `adyenCheckCapture` request the capture and wait for the `CAPTURE` webhook (event `AdyenCaptured`).

| Wait | Default |
|---|---|
| `waitForAdyenPendingPayment` | 60 minutes (`PT60M`) |
| Voucher payments after that | Until the voucher expiry plus `adyen.voucher.pending.grace.period` (`PT6H`); if the expiry is unknown, `adyen.voucher.pending.fallback.max.wait` (`P3D`) from order creation; never longer than `adyen.voucher.pending.max.wait` (`P30D`) |
| `waitForAdyenAuthorization`, `waitForAdyenCapture` | No timeout |

To change the 60 minutes, edit the `delay` of `waitForAdyenPendingPayment` in the `order-process.xml` of your order-process extension and rebuild. The voucher properties are defined in `adyenv6core/project.properties`; override them in `local.properties` with ISO-8601 durations.

An active `DynamicProcessDefinition` with the same code in the database takes precedence over the XML file. If orders do not follow `order-process.xml`, check the `DynamicProcessDefinition` items in Backoffice.

## Capture, refund and cancel

### Capture

The base store attribute `adyenImmediateCapture` (**Immediate capture flow**, default off) tells the plugin who captures.

- **Off.** The order process sends a capture request for the full order amount at the `takePayment` step. This applies to payment methods that support manual capture (cards, PayPal, Klarna, Afterpay, Ratepay, SEPA Direct Debit, Apple Pay, Google Pay, Amazon Pay, Twint); other methods are treated as captured. Set the capture delay of the merchant account in the Customer Area to manual.
- **On.** The plugin sends no capture request. Adyen captures by itself, immediately or after the capture delay set in the Customer Area.

The order process then waits for the `CAPTURE` webhook. With `adyenv6fulfilmentprocess` the `takePayment` step runs right after the fraud check; with `adyenv6ordermanagement` it runs after the consignments are completed.

The **Capture** action on an order in Backoffice (`adyenv6backoffice`) captures the full order total by hand while the order is authorized. The standard processes do not capture in parts. The demo extension `examples/adyenv6consignmentpartialcaptureexample` splits the order into consignments by delivery date and captures each consignment separately; it needs `adyenv6ordermanagement` and replaces `adyen-order-process`.

### Refund

Refunds start from a return request and run in the return process of `adyenv6ordermanagement`. When the goods are accepted, the process sends a refund for the return amount (or the custom refund amount, if set) and waits for the `REFUND` webhooks until the full amount is refunded. The refund is sent against the first payment transaction of the order.

`adyenv6fulfilmentprocess` has no return process. A refund made in the Customer Area is still recorded when the `REFUND` webhook arrives.

### Cancel

The **Cancel** action in Backoffice cancels the whole order. SAP Commerce denies canceling single entries, orders that are not authorized and orders that are already captured. A full cancellation calls Adyen's `cancelOrRefund` endpoint; the result is recorded when the `CANCELLATION` or `CANCEL_OR_REFUND` webhook arrives.
