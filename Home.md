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

<h3 id="credit-and-debit-cards" style="box-sizing: border-box; font-size: 24px; line-height: 32px; margin: 32px 0px 24px; padding: 32px 0px 0px; clear: both; font-weight: 600; position: relative; color: rgb(32, 48, 76); font-family: fakt, -apple-system, blinkmacsystemfont, &quot;Segoe UI&quot;, roboto, oxygen, ubuntu, cantarell, &quot;Open Sans&quot;, &quot;Helvetica Neue&quot;, sans-serif; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">Credit and debit cards<a class="anchorjs-link " aria-label="Anchor" data-anchorjs-icon="" href="https://docs-admin.is.adyen.com/plugins/hybris/supported-payment-methods#credit-and-debit-cards" data-element="mini-toc-hashed-url" style="box-sizing: border-box; background-color: transparent; color: rgb(0, 102, 255); cursor: pointer; text-decoration: none; opacity: 0; -webkit-font-smoothing: antialiased; font: 1em / 1 anchorjs-icons; padding-left: 0.375em;"></a></h2>

Payment method | Countries | Available
-- | -- | --
American Express | International |  Y
Bancontact(via the card component) | BE |  Y
Bancontact(its own component) | BE |  N
CARNET | MX |  Y
Cartes Bancaires | FR |  Y
China UnionPay | International |  Y
Diners | International |  Y
Discover | International |  Y
Elo | BR |  Y
Hipercard | BR |  Y
JCB | International |  Y
Maestro | International |  Y
Mastercard | International |  Y
Troy | TR |  Y
Visa | International |  Y

<h3 class="no-border" id="cash-and-atm" style="box-sizing: border-box; font-size: 24px; line-height: 32px; margin: 0px 0px 24px; padding: 16px 0px 0px; clear: both; font-weight: 600; position: relative; border-top: none; color: rgb(32, 48, 76); font-family: fakt, -apple-system, blinkmacsystemfont, &quot;Segoe UI&quot;, roboto, oxygen, ubuntu, cantarell, &quot;Open Sans&quot;, &quot;Helvetica Neue&quot;, sans-serif; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">Cash and ATM<a class="anchorjs-link " aria-label="Anchor" data-anchorjs-icon="" href="https://docs-admin.is.adyen.com/plugins/hybris/supported-payment-methods#cash-and-atm" data-element="mini-toc-hashed-url" style="box-sizing: border-box; background-color: transparent; color: rgb(0, 102, 255); cursor: pointer; text-decoration: none; opacity: 0; -webkit-font-smoothing: antialiased; font: 1em / 1 anchorjs-icons; padding-left: 0.375em;"></a></h2>

Payment method | Countries | Available
-- | -- | --
7-Eleven (Malaysia) | MY |  N
Alfamart Indonesian convenience stores | ID | N 
Boleto | BR |  N
ePay | MY |  N
Indomaret Indonesian convenience stores | ID |  N
Indonesian bank transfer | ID |  N
Japanese convenience stores | JP |  N
Multibanco | PT |  N
OXXO | MX |  N
Pay-easy /Japanese ATM | JP |  N
Pays buy (Tesco Lotus) | TH |  N
Philippines convenience stores | PH |  N
PhilippinesOver the counter bank& ATM | PH |  N
Russian cash terminals | RU |  N

<h3 class="no-border" id="direct-debit" style="box-sizing: border-box; font-size: 24px; line-height: 32px; margin: 0px 0px 24px; padding: 16px 0px 0px; clear: both; font-weight: 600; position: relative; border-top: none; color: rgb(32, 48, 76); font-family: fakt, -apple-system, blinkmacsystemfont, &quot;Segoe UI&quot;, roboto, oxygen, ubuntu, cantarell, &quot;Open Sans&quot;, &quot;Helvetica Neue&quot;, sans-serif; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">Direct Debit<a class="anchorjs-link " aria-label="Anchor" data-anchorjs-icon="" href="https://docs-admin.is.adyen.com/plugins/hybris/supported-payment-methods#direct-debit" data-element="mini-toc-hashed-url" style="box-sizing: border-box; background-color: transparent; color: rgb(0, 102, 255); cursor: pointer; text-decoration: none; opacity: 0; -webkit-font-smoothing: antialiased; font: 1em / 1 anchorjs-icons; padding-left: 0.375em;"></a></h2>

Payment method | Countries | Available
-- | -- | --
ACH Direct Debit | US |  N
BACS Direct Debit | GB |  N
SEPA Direct Debit | Eurozone |  Y

<h3 class="no-border" id="online-banking" style="box-sizing: border-box; font-size: 24px; line-height: 32px; margin: 0px 0px 24px; padding: 16px 0px 0px; clear: both; font-weight: 600; position: relative; border-top: none; color: rgb(32, 48, 76); font-family: fakt, -apple-system, blinkmacsystemfont, &quot;Segoe UI&quot;, roboto, oxygen, ubuntu, cantarell, &quot;Open Sans&quot;, &quot;Helvetica Neue&quot;, sans-serif; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">Online banking<a class="anchorjs-link " aria-label="Anchor" data-anchorjs-icon="" href="https://docs-admin.is.adyen.com/plugins/hybris/supported-payment-methods#online-banking" data-element="mini-toc-hashed-url" style="box-sizing: border-box; background-color: transparent; color: rgb(0, 102, 255); cursor: pointer; text-decoration: none; opacity: 0; -webkit-font-smoothing: antialiased; font: 1em / 1 anchorjs-icons; padding-left: 0.375em;"></a></h2>

Payment method | Countries | Available
-- | -- | --
Alfa-Click | RU |  N
BLIK | PL |  N
EPS | AT |  Y
giropay | DE |  Y
iDEAL | NL |  Y
Interac Online | CA |  Y
Japanese online banking | JP |  N
Online bankingIndia | IN |  N
Koreanonline banking | KR |  N
Malaysian online banking | MY |  N
MB WAY | PT |  Y
Philippines online banking | PH |  N
Pix | BR |  Y
Polish online banking (Dotpay) | PL |  Y
Promsvyazbankonline | RU |  N
Sberbank online | RU |  N
Sofort | AT, BE, CH,DE, ES, GB,IT, NL, PL |  Y
Klarna -Pay now | AT, BE, CH,DE, ES, GB,IT, NL, PL, SE |  Y
Thai online banking | TH |  N
Trustly | DK, FI, NO, SE, and more. |  Y
Vietnamese online banking through MoMo ATM | VN |  N

* Trustly is supported in more European countries. Contact [Support Team](https://www.adyen.help/hc/en-us/requests/new?ticket_form_id=360000705420) for more information.


<h3 class="no-border" id="buy-now-pay-later" style="box-sizing: border-box; font-size: 24px; line-height: 32px; margin: 0px 0px 24px; padding: 16px 0px 0px; clear: both; font-weight: 600; position: relative; border-top: none; color: rgb(32, 48, 76); font-family: fakt, -apple-system, blinkmacsystemfont, &quot;Segoe UI&quot;, roboto, oxygen, ubuntu, cantarell, &quot;Open Sans&quot;, &quot;Helvetica Neue&quot;, sans-serif; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">Buy Now Pay Later<a class="anchorjs-link " aria-label="Anchor" data-anchorjs-icon="" href="https://docs-admin.is.adyen.com/plugins/hybris/supported-payment-methods#buy-now-pay-later" data-element="mini-toc-hashed-url" style="box-sizing: border-box; background-color: transparent; color: rgb(0, 102, 255); cursor: pointer; text-decoration: none; opacity: 0; -webkit-font-smoothing: antialiased; font: 1em / 1 anchorjs-icons; padding-left: 0.375em;"></a></h2>

Payment method | Countries | Available
-- | -- | --
3x 4x Oney | FR, ES |  Y
Affirm | US |  Y
Afterpay | AU, CA, NZ, US |  Y
Clearpay | GB |  Y
Klarna - Pay later | AT, CH, DE, DK, FI, GB, NL, NO, SE, US |  Y
Klarna - Pay over time | AT, AU, CH, DE, DK, FI, GB, NO, SE, US |  Y
PayBright | CA |  Y
RatePay | AT, CH, DE, NL |  N
Zip | AU |  N


<h3 class="no-border" id="prepaid-and-gift-cards" style="box-sizing: border-box; font-size: 24px; line-height: 32px; margin: 0px 0px 24px; padding: 16px 0px 0px; clear: both; font-weight: 600; position: relative; border-top: none; color: rgb(32, 48, 76); font-family: fakt, -apple-system, blinkmacsystemfont, &quot;Segoe UI&quot;, roboto, oxygen, ubuntu, cantarell, &quot;Open Sans&quot;, &quot;Helvetica Neue&quot;, sans-serif; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">Prepaid and gift cards<a class="anchorjs-link " aria-label="Anchor" data-anchorjs-icon="" href="https://docs-admin.is.adyen.com/plugins/hybris/supported-payment-methods#prepaid-and-gift-cards" data-element="mini-toc-hashed-url" style="box-sizing: border-box; background-color: transparent; color: rgb(0, 102, 255); cursor: pointer; text-decoration: none; opacity: 0; -webkit-font-smoothing: antialiased; font: 1em / 1 anchorjs-icons; padding-left: 0.375em;"></a></h2>

Payment method | Countries | Available
-- | -- | --
Gift cards | International |  Y
PaySafeCard | International |  N

<h3 class="no-border" id="wallets" style="box-sizing: border-box; font-size: 24px; line-height: 32px; margin: 0px 0px 24px; padding: 16px 0px 0px; clear: both; font-weight: 600; position: relative; border-top: none; color: rgb(32, 48, 76); font-family: fakt, -apple-system, blinkmacsystemfont, &quot;Segoe UI&quot;, roboto, oxygen, ubuntu, cantarell, &quot;Open Sans&quot;, &quot;Helvetica Neue&quot;, sans-serif; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">Wallets<a class="anchorjs-link " aria-label="Anchor" data-anchorjs-icon="" href="https://docs-admin.is.adyen.com/plugins/hybris/supported-payment-methods#wallets" data-element="mini-toc-hashed-url" style="box-sizing: border-box; background-color: transparent; color: rgb(0, 102, 255); cursor: pointer; text-decoration: none; opacity: 0; -webkit-font-smoothing: antialiased; font: 1em / 1 anchorjs-icons; padding-left: 0.375em;"></a></h2>

Payment method | Countries | Available
-- | -- | --
African eWalletsand eBanking | GH, KE,TZ, UG |  N
Alipay | CN |  N
Alipay HK | HK |  N
Amazon Pay | Depends on business location |  Y
Apple Pay | International |  Y
Bancontact mobile | BE |  Y
DANA | ID |  N
Doku wallet | ID |  N
GCash | PH |  N
GrabPay | MY, PH, SG |  N
Google Pay | International |  Y
KakaoPay | KR |  N
Masterpass | International |  N
MobilePay | DK, FI |  N
MOLPay | International |  Y
MoMo Wallet | VN |  N
PayCo | KR |  N
PayMaya | PH |  N
Paytm | IN |  N
PayPal | International |  Y
Qiwi | KZ, RU, UA |  N
Swish | SE |  N
Samsung Pay | International |  N
Twint | CH |  N
Vipps | NO |  N
Visa Click to Pay | AU, BR, FR, GB, HK, IE, PL, SG, SP |  N
Wallets India | IN |  N
WebMoney | RU |  N
WeChatPay | CN |  N
Yandex Money | RU |  N





***


## Before getting started
Before you begin to integrate, make sure you have followed the [Get started with Adyen guide](https://docs-admin.is.adyen.com/get-started-with-adyen) to:

* Get an overview of the steps needed to accept live payments.
* Create your test account.
While you wait for your application for a live account to be approved, you can [start your integration using your test account](https://docs-admin.is.adyen.com/plugins/hybris/set-up-the-add-on).

If your application is approved, follow our [go-live checklist](https://docs-admin.is.adyen.com/plugins/hybris/go-live-checklist) to make sure you've got everything set up correctly.

***


