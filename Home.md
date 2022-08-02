One integration gives you access to all features of the Adyen payments platform, including all global and preferred local payment methods, recurring payments, risk management, and conversion optimization. Integrate Adyen via SAP B2C Accelerator and take advantage of pre-built storefront components to get you up and running quickly.

# SAP Commerce Cloud (Hybris) Adyen Plugin

***

## Supported versions
If you want to offer PayPal as a payment method, you have to use add-on version [7.1.0](https://docs-admin.is.adyen.com/plugins/hybris/release-notes#releaseNote=2020-09-22-sap-commerce-(hybris)-7.1.0) or later.

This documentation reflects the latest version of the add-on. You can find the latest version on [GitHub](https://github.com/Adyen/adyen-hybris/tree/master). Our add-on supports the following:

SAP version 6.0 or later.
SAP version 1905 (only available in add-on version 6.4.0 or later).
We cannot offer support if you are not using the default SAP checkout. We do not recommend customizing the add-on, because this could make it harder to upgrade and maintain your integration. If you decide to customize, we recommend that you:

Keep track of the custom code added to your integration.
Create an issue on [GitHub](https://github.com/Adyen/adyen-hybris/issues) if you want to suggest a new feature for the add-on.

***

## Features
- **Credit cards**: accept credit card payments on your website and mobile application, without redirecting to an external website. Sensitive cardholder data is collected securely using our [Card Component](https://docs-admin.is.adyen.com/payment-methods/cards/web-component), which reduces your [PCI DSS-compliance](https://docs-admin.is.adyen.com/get-started-with-adyen/payment-glossary#pci-compliance) requirements.
- **[Dynamic 3D Secure 2 authentication](https://docs-admin.is.adyen.com/risk-management/dynamic-3d-secure)**,  including [AVS](https://docs-admin.is.adyen.com/risk-management/configure-standard-risk-rules/consistency-rules#billing-address-does-not-match-cardholder-address-avs) checks.
- **Local payment methods**: accept local payment methods including [iDEAL](https://docs-admin.is.adyen.com/payment-methods/ideal), [Sofort](https://docs-admin.is.adyen.com/payment-methods/sofort), [Klarna](https://docs-admin.is.adyen.com/payment-methods/klarna), [Giropay](https://docs-admin.is.adyen.com/payment-methods/giropay), [Google Pay](https://docs-admin.is.adyen.com/payment-methods/google-pay), and many others.
- **In-store payments**: accept in-person payments from payment terminals.
- **Backend orders**: initiate backend orders (MOTO), with the option to use stored payment methods.
- **[Tokenization](https://docs-admin.is.adyen.com/online-payments/tokenization)**: offer returning shoppers a faster checkout experience by saving their card details, or implement subscription payments on POS.
- **Revenue Protect**: use [our risk management system](https://docs-admin.is.adyen.com/get-started-with-adyen/payment-glossary#risk-management-revenueprotect)to identify and block fraudsters, while reducing friction for legitimate shoppers. You can either fully automate the risk management process, or add [manual review](https://docs-admin.is.adyen.com/risk-management/case-management) for certain payments.

***

## Supported payment methods

Below is a list of payment methods supported in the latest version of the add-on.
_Our add-on currently does not support express payment methods, where the Pay button is on the product page._
If you want a new payment method to be added to our add-on, open an issue on [GitHub](https://github.com/Adyen/adyen-hybris/issues).

### Add payment methods to your account
Before you can use new payment methods, you need to add them to your account:

1. Log in to your Adyen Customer Area.
* For a test integration, log in to your [test Customer Area](https://ca-test.adyen.com/).
* For a live integration, log in to your [live Customer Area](https://ca-live.adyen.com/).
2. Switch to your merchant account.
3. Go to Settings > Payment methods.
4. Select Request payment methods.
5. Start entering the name of the payment method, then select it from the drop-down list.
6. Select Submit.

<h2 id="credit-and-debit-cards" style="box-sizing: border-box; font-size: 24px; line-height: 32px; margin: 32px 0px 24px; padding: 32px 0px 0px; clear: both; font-weight: 600; position: relative; color: rgb(32, 48, 76); font-family: fakt, -apple-system, blinkmacsystemfont, &quot;Segoe UI&quot;, roboto, oxygen, ubuntu, cantarell, &quot;Open Sans&quot;, &quot;Helvetica Neue&quot;, sans-serif; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">Credit and debit cards<a class="anchorjs-link " aria-label="Anchor" data-anchorjs-icon="" href="https://docs-admin.is.adyen.com/plugins/hybris/supported-payment-methods#credit-and-debit-cards" data-element="mini-toc-hashed-url" style="box-sizing: border-box; background-color: transparent; color: rgb(0, 102, 255); cursor: pointer; text-decoration: none; opacity: 0; -webkit-font-smoothing: antialiased; font: 1em / 1 anchorjs-icons; padding-left: 0.375em;"></a></h2>

Payment method | Countries | Available
-- | -- | --
American Express | International |  
Bancontact(via the card component) | BE |  
Bancontact(its own component) | BE |  
CARNET | MX |  
Cartes Bancaires | FR |  
China UnionPay | International |  
Diners | International |  
Discover | International |  
Elo | BR |  
Hipercard | BR |  
JCB | International |  
Maestro | International |  
Mastercard | International |  
Troy | TR |  
Visa | International |  



***


## Before getting started
Before you begin to integrate, make sure you have followed the [Get started with Adyen guide](https://docs-admin.is.adyen.com/get-started-with-adyen) to:

* Get an overview of the steps needed to accept live payments.
* Create your test account.
While you wait for your application for a live account to be approved, you can [start your integration using your test account](https://docs-admin.is.adyen.com/plugins/hybris/set-up-the-add-on).

If your application is approved, follow our [go-live checklist](https://docs-admin.is.adyen.com/plugins/hybris/go-live-checklist) to make sure you've got everything set up correctly.

***


