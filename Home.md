One integration gives you access to all features of the Adyen payments platform, including all global and preferred local payment methods, recurring payments, risk management, and conversion optimization. Integrate Adyen via SAP B2C Accelerator and take advantage of pre-built storefront components to get you up and running quickly.

# SAP Commerce Cloud (Hybris) Adyen Plugin


## Supported versions
If you want to offer PayPal as a payment method, you have to use plugin version [7.1.0](https://docs-admin.is.adyen.com/plugins/hybris/release-notes#releaseNote=2020-09-22-sap-commerce-(hybris)-7.1.0) or later.

This documentation reflects the latest version of the plugin. You can find the latest version on [GitHub](https://github.com/Adyen/adyen-hybris/tree/master). Our plugin supports the following:

SAP version 1905 or later.
We cannot offer support if you are not using the default SAP checkout. We do not recommend customizing the plugin, because this could make it harder to upgrade and maintain your integration. If you decide to customize, we recommend that you:

Keep track of the custom code added to your integration.
Create an issue on [GitHub](https://github.com/Adyen/adyen-hybris/issues) if you want to suggest a new feature for the plugin.

## Features
- **Credit cards**: accept credit card payments on your website and mobile application, without redirecting to an external website. Sensitive cardholder data is collected securely using our [Card Component](https://docs-admin.is.adyen.com/payment-methods/cards/web-component), which reduces your [PCI DSS-compliance](https://docs-admin.is.adyen.com/get-started-with-adyen/payment-glossary#pci-compliance) requirements.
- **[Dynamic 3D Secure 2 authentication](https://docs-admin.is.adyen.com/risk-management/dynamic-3d-secure)**,  including [AVS](https://docs-admin.is.adyen.com/risk-management/configure-standard-risk-rules/consistency-rules#billing-address-does-not-match-cardholder-address-avs) checks.
- **Local payment methods**: accept local payment methods including [iDEAL](https://docs-admin.is.adyen.com/payment-methods/ideal), [Sofort](https://docs-admin.is.adyen.com/payment-methods/sofort), [Klarna](https://docs-admin.is.adyen.com/payment-methods/klarna), [Giropay](https://docs-admin.is.adyen.com/payment-methods/giropay), [Google Pay](https://docs-admin.is.adyen.com/payment-methods/google-pay), and many others.
- **In-store payments**: accept in-person payments from payment terminals.
- **Backend orders**: initiate backend orders (MOTO), with the option to use stored payment methods.
- **[Tokenization](https://docs-admin.is.adyen.com/online-payments/tokenization)**: offer returning shoppers a faster checkout experience by saving their card details, or implement subscription payments on POS.
- **Revenue Protect**: use [our risk management system](https://docs-admin.is.adyen.com/get-started-with-adyen/payment-glossary#risk-management-revenueprotect)to identify and block fraudsters, while reducing friction for legitimate shoppers. You can either fully automate the risk management process, or add [manual review](https://docs-admin.is.adyen.com/risk-management/case-management) for certain payments.

## Supported payment methods

Below is a list of payment methods supported in the latest version of the plugin.
_Our plugin currently does not support express payment methods, where the Pay button is on the product page._
If you want a new payment method to be added to our plugin, open an issue on [GitHub](https://github.com/Adyen/adyen-hybris/issues).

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
Paytm | IN |  Y
PayPal | International |  Y
Qiwi | KZ, RU, UA |  N
Swish | SE |  N
Samsung Pay | International |  N
Twint | CH |  N
Vipps | NO |  N
Visa Click to Pay | AU, BR, FR, GB, HK, IE, PL, SG, SP |  N
Wallets India | IN |  Y
UPI | IN |  Y
WebMoney | RU |  N
WeChatPay | CN |  N
Yandex Money | RU |  N

***

# Installation Instructions

## Before getting started
Before you begin to integrate, make sure you have followed the [Get started with Adyen guide](https://docs-admin.is.adyen.com/get-started-with-adyen) to:

* Get an overview of the steps needed to accept live payments.
* Create your test account.
While you wait for your application for a live account to be approved, you can [start your integration using your test account](https://docs-admin.is.adyen.com/plugins/hybris/set-up-the-add-on).

If your application is approved, follow our [go-live checklist](https://docs-admin.is.adyen.com/plugins/hybris/go-live-checklist) to make sure you've got everything set up correctly.

## Set-up the plugin
To use the Adyen payments plugin for SAP Commerce, you need to install the plugin and configure it in your SAP back office and in the Adyen [Customer Area](https://ca-test.adyen.com/).

Adyen's payments plugin for SAP Commerce is open-source and available on [GitHub](https://github.com/Adyen/adyen-hybris/tree/master). To install it:

1. Download the latest version available on [GitHub](https://github.com/Adyen/adyen-hybris/tree/master).
2. Copy the files to: **${HYBRIS_BIN_DIR} > Custom > [YourHybrisInstallationFolder].**
3. Verify the folder and file permissions of the copied files.
4. Add the Adyen extensions to the **config/localextensions.xml file**:

`<extension dir="${HYBRIS_BIN_DIR}/custom/adyenv6core"/>`

`<extension dir="${HYBRIS_BIN_DIR}/custom/adyenv6b2ccheckoutaddon"/>`

`<extension dir="${HYBRIS_BIN_DIR}/custom/adyenv6backoffice"/>`

To configure the Adyen notification service, add:

`<extension dir="${HYBRIS_BIN_DIR}/custom/adyen-hybris/adyenv6notification"/>`

If you are using **yacceleratorordermanagement (b2c_acc_oms recipe for 6.x and b2c_b2b_acc_oms for 1905)**, also add:

`<extension dir="${HYBRIS_BIN_DIR}/custom/adyenv6ordermanagement"/>`

If you are using **yacceleratorfulfilment (b2c_acc recipe for 6.x and b2c_acc_plus_ for 1905)**, also add:

`<extension dir="${HYBRIS_BIN_DIR}/custom/adyen-hybris/adyenv6fulfilmentprocess"/>`

5. Modify the config/local.properties file:
* Append ,/[^/]+(/[^?]*)+(adyen-response)$,/adyen(/[^?]*)+$ to the csrf.allowed.url.patterns value.
* Add is3DS2allowed = true.
6. Install the Adyen plugin into your existing storefront template:
`cd bin/platform`

`. ./setantenv.sh`

`ant addoninstall -Daddonnames="adyenv6b2ccheckoutaddon" -DaddonStorefront.yacceleratorstorefront="yacceleratorstorefront"`

`ant clean all`

## Configure the plugin
1. Log in to your SAP back office
2. Go to BaseStore > Adyen. 
This opens a page with settings for the Adyen plugin. 
3. Configure the settings by following the instructions below.

### Account settings
Fill out the following fields:

_**Merchant account name**_ - The name of your Adyen merchant account for which the payments will be processed. You can find this in the upper-right corner of your [Customer Area](https://ca-test.adyen.com/). 

_**Immediate capture flow**_ - This has to match the [capture delay](https://docs.adyen.com/online-payments/capture) that you set in the Adyen [Customer Area](https://ca-test.adyen.com/).
_If you set Capture Delay to manual, set Immediate capture flow to False. Otherwise, set Immediate capture flow to True._
To set the capture delay in the Adyen [Customer Area](https://ca-test.adyen.com/):
1. Log in to your Adyen [Customer Area](https://ca-test.adyen.com/).
2. Go to Account > Settings.
3. In the Capture Delay drop-down menu, select one of the following: 
* immediate if you want payments to be captured immediately after authorisation (this is the default setting).
* the number of days between authorisation and automatic capture.
* manual if you want to capture all payments manually from the SAP back office.
4. Select Submit.

_**Allowed Credit Card Types**_ - Select which credit card types you want to allow in the checkout form. You also need to enable these credit card types in the Adyen [Customer Area](https://ca-test.adyen.com/).  

_**Recurring contract type**_ - Select the [type of recurring transactions](https://docs.adyen.com/online-payments/tokenization/create-and-use-tokens) that you want to enable. Possible values:
* **RECURRING**  – Enable stored payment methods for shopper-not-present transactions.
* **ONECLICK** – Enable stored payment methods for shopper-present transactions. For credit cards, the shopper needs to enter their CVC/CVV to complete the payment.
* **RECURRING, ONECLICK** – Enable stored payment methods for both shopper-present and shopper-not-present transactions. |

_**Adyen Test mode**_ - Select True if you are using the Adyen test environment, and False if you are using the Adyen live environment. |

_**Enable Guest Checkout Tokenization**_ - Select True if you want to enable tokenization of card payment details of guest users. Default is false. 

_**Region selector**	_ - The region selected for your merchant data center.

### API settings
For authenticating API requests from your SAP back office, you need to set up an API key. 

You first need to set up an API key in your Adyen [Customer Area](https://ca-test.adyen.com/):

1. Log in to your [Customer Area](https://ca-test.adyen.com/).
2. Go to Developers > API credentials, and select the API credential username for your integration, for example ws@Company.[YourCompanyAccount].
3. Under Server settings > Authentication select the API key tab.
4. Select Generate API key.
5. Select the copy icon and store your API key securely in your system.
6. Select Save changes.

Then fill out the following fields in your SAP back office:

_**API Endpoint URL Prefix**_ - Enter the URL prefix [random]-[company name] from your Adyen live [Customer Area](https://ca-live.adyen.com/) > Account > API URLs. For more information, refer to [Checkout endpoints](https://docs.adyen.com/development-resources/live-endpoints).

_**Web Service User API Key**	_ - The API key from your Adyen [Customer Area](https://ca-test.adyen.com/).


### Client key settings
When using the plugin on versions 9.0.0 and above, you need to set up [client key](https://docs.adyen.com/development-resources/client-side-authentication) for client-side authentication. The client key is linked to your API credential and a list of domains from which we expect to get your client-side requests.

You first need to set up a client key in your Adyen [Customer Area](https://ca-test.adyen.com/):

1. Log in to your [Customer Area](https://ca-test.adyen.com/).
2. Go to Developers > API credentials, and select the credential username for your integration, for example ws@Company.[YourCompanyAccount].
3. Under Client settings > Authentication select the Client key tab.
4. Select Generate client key.
5. Select the copy icon  and store your client key securely in your system.
6. Under Add allowed origins, enter your [domains](https://docs.adyen.com/development-resources/client-side-authentication#allowed-origins) and select Add.
7. Select Save changes.

Then fill out the following field in your SAP back office:

_**Web Service User Client Key**_ - The client key from your Adyen [Customer Area](https://ca-test.adyen.com/).

### Additional data in API response settings 

To process the response received from Adyen, you need to configure your merchant account to include additional data in the API response.

1. Log in to your [Customer Area](https://ca-test.adyen.com/) with your merchant-level account.
2. Go to Developers > API URLs.
3. In the Additional data in API response section, select the following fields:

* Variant: Required. This provides the payment method in the response.
* Acquirer result: This provides additional information such as AuthCode and AvsResult.
* Cardholder name
* Card bin
* Card summary
* Expiry date
* 3D Secure result: This provides 3D Secure-related information.
* Fraud result: This provides fraud check results.

### Server notification settings
To inform your SAP back office of payment status changes, Adyen uses [notifications](https://docs.adyen.com/development-resources/webhooks), sent as HTTP callbacks (webhooks) to endpoints on your server.

You first need to set up notifications in your Adyen [Customer Area](https://ca-test.adyen.com/).

1. Log in to your [Customer Area](https://ca-test.adyen.com/).
2. Select Developers > Webhooks.
3. Select + Webhook.
4. Under Recommended webhooks > Standard notification select Add.
5. Select the toggle to make the standard notification Enabled.
6. Select the edit icon  for Server configuration.
7. Enter:
* URL: Your website URL followed by adyenv6notification/adyen/v6/notification/[SiteId]/json.
* Method: JSON
* SSL Version: TLSv1.2
Select Apply.
8. Under Security > Basic authentication, select the edit icon . Enter your server's username and password. Select Apply.
9. Select Save changes.

Then fill out the following fields in your **SAP back office**:

_**Server Communication HTTP Basic username**_ - The username for notifications from your Adyen [Customer Area](https://ca-test.adyen.com/).
_**Server Communication HTTP Basic password**_ - The password for notifications from your Adyen [Customer Area](https://ca-test.adyen.com/).
_**Test notifications**_
To test whether notifications have been configured correctly: 

1. Log in to your [Customer Area](https://ca-test.adyen.com/).
2. Select Developers > Webhooks.
3. Select the edit icon  for the webhook you wish to test.
4. Select Test configuration.
5. Select the notifications you want to test.
6. Select Test to run the test. You can use the  icon to see the details of the test notification that was sent.

### Point of sale (POS) settings
To configure the plugin for in-person payments, fill out the following fields in your SAP back office:

_**POS Merchant Account**_ - The name of your Adyen merchant account for which the point of sale transactions will be processed. You can find this in the upper-right corner of your [Customer Area](https://ca-test.adyen.com/). This can be the same merchant account that you added under Account settings.

_**POS API Key**_ - The API key associated with your merchant account for point of sale. For instructions on how to find this, refer to [API settings](https://docs.adyen.com/plugins/hybris/set-up-the-add-on#api-settings).

_**POS Store ID**_ - The ID of your store for processing point of sale payments. To find this, log in to your [Customer Area](https://ca-test.adyen.com/) with your merchant account, and go to Point of sale > Stores.

_**Recurring contract type**_	- If you want to save the payment details of an in-store shopper, you need to choose the type of recurring contract that you want to use:

* NONE – Do not enable stored payment methods.
* RECURRING – Enable stored payment methods for shopper-not-present transactions.
* ONECLICK – Enable stored payment methods for shopper-present transactions. For credit cards, the shopper needs to enter their CVC/CVV to complete the payment.
* RECURRING,ONECLICK – Enable stored payment methods for both shopper-present and shopper-not-present transactions.

To find the payment receipt for a point-of-sale transaction:

1. Log in to your SAP back office.
2. Go to the Orders section, and click on the transaction.
3. Go to the PAYMENT AND DELIVERY tab, and select PaymentInfo.

This opens a new window containing the POS Receipt field.

### Boleto
To accept [Boleto](https://docs.adyen.com/payment-methods/boleto-bancario) payments:
1. In your SAP back office, go to the Advanced Settings section.
2. Set Enable Boleto to True.

### PayPal
To accept [PayPal](https://docs.adyen.com/payment-methods/paypal) payments, you need to add your PayPal Merchant ID to your configuration:

1. Follow the steps in [Obtaining your PayPal Merchant ID](https://docs.adyen.com/payment-methods/paypal/web-component#paypal-merchant-id)
to find your PayPal Merchant ID.
2. In your SAP back office, go to the Advanced Settings section.
3. In the PayPal Merchant ID field, enter your ID.


