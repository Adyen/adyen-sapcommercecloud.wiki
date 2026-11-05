The Adyen plugin for SAP Commerce Cloud connects your storefront to the Adyen payments platform. Shoppers pay through Adyen Web (Drop-in and Components), SAP Commerce calls the Adyen Checkout API, and Adyen webhooks keep payments and orders up to date.

This wiki covers plugin release **13.6.0** and the Composable Storefront library **`@adyen/adyen-spartacus` 1.6.0**.

## Compatibility

| Component | Version |
|---|---|
| Adyen plugin for SAP Commerce Cloud | 13.6.0 |
| SAP Commerce Cloud | 2211-jdk21 (Spring 6, Java 21) |
| Adyen Java API library | 42.0.1 |
| Adyen Checkout API | v71 |
| Adyen Web | 6.40.1 in the Accelerator storefront, `^6.46.0` in the React checkout and the Composable Storefront library |
| `@adyen/adyen-spartacus` | 1.6.0, for Angular 21 and SAP Composable Storefront 221121.7.0 |

## Supported storefronts

| Storefront | How it integrates |
|---|---|
| Accelerator storefront | JSP checkout add-on |
| Accelerator storefront with React checkout | React single-page checkout calling the plugin's storefront API |
| Composable Storefront (Spartacus) | `@adyen/adyen-spartacus` library calling the plugin's OCC endpoints |

The features available in each storefront are listed in [Payment Methods and Features](Payment-Methods-and-Features#feature-availability).

## Features

- **Payments**: cards with 3D Secure 2, wallets, local payment methods, buy now pay later, vouchers and gift cards.
- **Express checkout**: Apple Pay, Google Pay and PayPal buttons outside the checkout.
- **Stored payment methods**: one-click payments, tokenization and card management in My Account.
- **Gift cards and partial payments**: split one order across a gift card and another payment method.
- **Adyen Giving**: donations on the order confirmation page.
- **Order management**: webhook-driven payment status, capture, refund and cancellation, including partial amounts.
- **Subscription billing**: subscriptions charged through Recurly or Chargebee with the shopper's stored Adyen token.
- **Configuration per base store** in Backoffice, with support for multiple merchant accounts.

## Where to start

| I want to… | Read |
|---|---|
| Understand how the plugin is built | [Architecture](Architecture) |
| Install the plugin from scratch | [Installation](Installation) |
| Upgrade, or add extensions to an existing installation | [Upgrading](Upgrading) |
| Look up a setting | [Configuration](Configuration) |
| Set up webhooks, capture and refunds | [Webhooks and Order Management](Webhooks-and-Order-Management) |
| Enable a payment method or feature | [Payment Methods and Features](Payment-Methods-and-Features) |
| Sell subscriptions | [Subscription Billing](Subscription-Billing) |
| Use the Composable Storefront | [Composable Storefront (Spartacus)](Composable-Storefront) |
| Build my own headless frontend | [API Reference](API) |
| Fix a problem | [Troubleshooting](Troubleshooting) |

## Support

- Report bugs and request features in [GitHub issues](https://github.com/Adyen/adyen-sapcommercecloud/issues).
- For questions about your Adyen account, contact [Adyen Support](https://support.adyen.com/hc/en-us/requests/new?ticket_form_id=360000705420).
- Release notes are published with each [GitHub release](https://github.com/Adyen/adyen-sapcommercecloud/releases).
- Contributions are welcome; see [CONTRIBUTING.md](https://github.com/Adyen/adyen-sapcommercecloud/blob/develop/CONTRIBUTING.md).
