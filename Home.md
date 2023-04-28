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

Payment method | Countries
-- | -- 
American Express | International
Bancontact(via the card component) | BE
Cartes Bancaires | FR
China UnionPay | International
Diners | International
Discover | International
Elo | BR 
Hipercard | BR
JCB | International
Maestro | International
Mastercard | International
Visa | International
Dankort | DK
Hipercard | BR 

<h3 class="no-border" id="cash-and-atm" style="box-sizing: border-box; font-size: 24px; line-height: 32px; margin: 0px 0px 24px; padding: 16px 0px 0px; clear: both; font-weight: 600; position: relative; border-top: none; color: rgb(32, 48, 76); font-family: fakt, -apple-system, blinkmacsystemfont, &quot;Segoe UI&quot;, roboto, oxygen, ubuntu, cantarell, &quot;Open Sans&quot;, &quot;Helvetica Neue&quot;, sans-serif; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">Cash and ATM<a class="anchorjs-link " aria-label="Anchor" data-anchorjs-icon="" href="https://docs-admin.is.adyen.com/plugins/hybris/supported-payment-methods#cash-and-atm" data-element="mini-toc-hashed-url" style="box-sizing: border-box; background-color: transparent; color: rgb(0, 102, 255); cursor: pointer; text-decoration: none; opacity: 0; -webkit-font-smoothing: antialiased; font: 1em / 1 anchorjs-icons; padding-left: 0.375em;"></a></h2>

Payment method | Countries
-- | -- 
Boleto | BR 
Multibanco | PT

<h3 class="no-border" id="direct-debit" style="box-sizing: border-box; font-size: 24px; line-height: 32px; margin: 0px 0px 24px; padding: 16px 0px 0px; clear: both; font-weight: 600; position: relative; border-top: none; color: rgb(32, 48, 76); font-family: fakt, -apple-system, blinkmacsystemfont, &quot;Segoe UI&quot;, roboto, oxygen, ubuntu, cantarell, &quot;Open Sans&quot;, &quot;Helvetica Neue&quot;, sans-serif; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">Direct Debit<a class="anchorjs-link " aria-label="Anchor" data-anchorjs-icon="" href="https://docs-admin.is.adyen.com/plugins/hybris/supported-payment-methods#direct-debit" data-element="mini-toc-hashed-url" style="box-sizing: border-box; background-color: transparent; color: rgb(0, 102, 255); cursor: pointer; text-decoration: none; opacity: 0; -webkit-font-smoothing: antialiased; font: 1em / 1 anchorjs-icons; padding-left: 0.375em;"></a></h2>

Payment method | Countries 
-- | -- 
SEPA Direct Debit | Eurozone 

<h3 class="no-border" id="online-banking" style="box-sizing: border-box; font-size: 24px; line-height: 32px; margin: 0px 0px 24px; padding: 16px 0px 0px; clear: both; font-weight: 600; position: relative; border-top: none; color: rgb(32, 48, 76); font-family: fakt, -apple-system, blinkmacsystemfont, &quot;Segoe UI&quot;, roboto, oxygen, ubuntu, cantarell, &quot;Open Sans&quot;, &quot;Helvetica Neue&quot;, sans-serif; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">Online banking<a class="anchorjs-link " aria-label="Anchor" data-anchorjs-icon="" href="https://docs-admin.is.adyen.com/plugins/hybris/supported-payment-methods#online-banking" data-element="mini-toc-hashed-url" style="box-sizing: border-box; background-color: transparent; color: rgb(0, 102, 255); cursor: pointer; text-decoration: none; opacity: 0; -webkit-font-smoothing: antialiased; font: 1em / 1 anchorjs-icons; padding-left: 0.375em;"></a></h2>

Payment method | Countries
-- | -- 
EPS | AT 
giropay | DE
iDEAL | NL
Interac Online | CA
Online bankingIndia | IN
MB WAY | PT 
Pix | BR 
Polish online banking (Dotpay) | PL
Sofort | AT, BE, CH,DE, ES, GB,IT, NL, PL
Klarna -Pay now | AT, BE, CH,DE, ES, GB,IT, NL, PL, SE
Thai online banking | TH
Trustly | DK, FI, NO, SE, and more.

* Trustly is supported in more European countries. Contact [Support Team](https://www.adyen.help/hc/en-us/requests/new?ticket_form_id=360000705420) for more information.


<h3 class="no-border" id="buy-now-pay-later" style="box-sizing: border-box; font-size: 24px; line-height: 32px; margin: 0px 0px 24px; padding: 16px 0px 0px; clear: both; font-weight: 600; position: relative; border-top: none; color: rgb(32, 48, 76); font-family: fakt, -apple-system, blinkmacsystemfont, &quot;Segoe UI&quot;, roboto, oxygen, ubuntu, cantarell, &quot;Open Sans&quot;, &quot;Helvetica Neue&quot;, sans-serif; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">Buy Now Pay Later<a class="anchorjs-link " aria-label="Anchor" data-anchorjs-icon="" href="https://docs-admin.is.adyen.com/plugins/hybris/supported-payment-methods#buy-now-pay-later" data-element="mini-toc-hashed-url" style="box-sizing: border-box; background-color: transparent; color: rgb(0, 102, 255); cursor: pointer; text-decoration: none; opacity: 0; -webkit-font-smoothing: antialiased; font: 1em / 1 anchorjs-icons; padding-left: 0.375em;"></a></h2>

Payment method | Countries
-- | -- 
3x 4x Oney | FR, ES
Affirm | US
Afterpay | AU, CA, NZ, US
Clearpay | GB
Klarna - Pay later | AT, CH, DE, DK, FI, GB, NL, NO, SE, US
Klarna - Pay over time | AT, AU, CH, DE, DK, FI, GB, NO, SE, US
PayBright | CA 
RatePay | AT, CH, DE, NL


<h3 class="no-border" id="prepaid-and-gift-cards" style="box-sizing: border-box; font-size: 24px; line-height: 32px; margin: 0px 0px 24px; padding: 16px 0px 0px; clear: both; font-weight: 600; position: relative; border-top: none; color: rgb(32, 48, 76); font-family: fakt, -apple-system, blinkmacsystemfont, &quot;Segoe UI&quot;, roboto, oxygen, ubuntu, cantarell, &quot;Open Sans&quot;, &quot;Helvetica Neue&quot;, sans-serif; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">Prepaid and gift cards<a class="anchorjs-link " aria-label="Anchor" data-anchorjs-icon="" href="https://docs-admin.is.adyen.com/plugins/hybris/supported-payment-methods#prepaid-and-gift-cards" data-element="mini-toc-hashed-url" style="box-sizing: border-box; background-color: transparent; color: rgb(0, 102, 255); cursor: pointer; text-decoration: none; opacity: 0; -webkit-font-smoothing: antialiased; font: 1em / 1 anchorjs-icons; padding-left: 0.375em;"></a></h2>

Payment method | Countries 
-- | -- 
Gift cards | International 

<h3 class="no-border" id="wallets" style="box-sizing: border-box; font-size: 24px; line-height: 32px; margin: 0px 0px 24px; padding: 16px 0px 0px; clear: both; font-weight: 600; position: relative; border-top: none; color: rgb(32, 48, 76); font-family: fakt, -apple-system, blinkmacsystemfont, &quot;Segoe UI&quot;, roboto, oxygen, ubuntu, cantarell, &quot;Open Sans&quot;, &quot;Helvetica Neue&quot;, sans-serif; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">Wallets<a class="anchorjs-link " aria-label="Anchor" data-anchorjs-icon="" href="https://docs-admin.is.adyen.com/plugins/hybris/supported-payment-methods#wallets" data-element="mini-toc-hashed-url" style="box-sizing: border-box; background-color: transparent; color: rgb(0, 102, 255); cursor: pointer; text-decoration: none; opacity: 0; -webkit-font-smoothing: antialiased; font: 1em / 1 anchorjs-icons; padding-left: 0.375em;"></a></h2>

Payment method | Countries
-- | --
Amazon Pay | Depends on business location
Apple Pay | International
Bancontact mobile(via card component) | BE 
Google Pay | International
MOLPay | International 
Paytm | IN
PayPal | International
Wallets India | IN 
UPI | IN

***

# Installation Instructions

## Before you begin

* Create a test account with Adyen. 
* With this, you have access to the [test Customer Area](https://ca-test.adyen.com/), 
* Apply for a [live account](https://docs.adyen.com/get-started-with-adyen/application-requirements). 
* While you wait for your live account credentials, you can start integrating by using your test account.

## Installing the add-on

Adyen's payments add-on for SAP Commerce is open-source and available on [GitHub](https://github.com/Adyen/adyen-hybris/tree/master). To install it:

1. Download the latest version available on [GitHub](https://github.com/Adyen/adyen-hybris/tree/master).
2. Copy the files to: ${HYBRIS_BIN_DIR} > Custom > [YourHybrisInstallationFolder].
3. Verify the folder and file permissions of the copied files.
4. Add the Adyen extensions to the config/localextensions.xml file

   >
        <extension dir="${HYBRIS_BIN_DIR}/custom/adyenv6core"/>
        <extension dir="${HYBRIS_BIN_DIR}/custom/adyenv6b2ccheckoutaddon"/>
        <extension dir="${HYBRIS_BIN_DIR}/custom/adyenv6backoffice"/>

    * To configure the Adyen notification service, add:
     >
         <extension dir="${HYBRIS_BIN_DIR}/custom/adyen-hybris/adyenv6notification"/>

    * If you are using yacceleratorordermanagement (b2c_acc_oms recipe for 6.x and b2c_b2b_acc_oms for 2005), also add:
     >
         <extension dir="${HYBRIS_BIN_DIR}/custom/adyenv6ordermanagement"/>

    * If you are using yacceleratorfulfilment (b2c_acc recipe for 6.x and b2c_acc_plus_ for 2005), also add:
     >
         <extension dir="${HYBRIS_BIN_DIR}/custom/adyen-hybris/adyenv6fulfilmentprocess"/>

5. Modify the config/local.properties file:
    * Append ,/[^/]+(/[^?]*)+(adyen-response)$,/adyen(/[^?]*)+$ to the csrf.allowed.url.patterns value.
    * Add is3DS2allowed = true.

6. Install the Adyen add-on into your existing storefront template:
  >
      cd bin/platform
      . ./setantenv.sh
      ant addoninstall -Daddonnames="adyenv6b2ccheckoutaddon" -DaddonStorefront.yacceleratorstorefront="yacceleratorstorefront"
      ant clean all


## Configuring the add-on
1. Log in to your SAP back office
1. Go to BaseStore > Adyen. (This opens a page with settings for the Adyen add-on.) 
1. Configure the settings by following the instructions below.

### Account settings
Fill out the following fields:

**Merchant account name**

  * The name of your Adyen merchant account for which the payments will be processed. You can find this in the upper-right corner of your [Customer Area](https://ca-test.adyen.com/).

**Immediate capture flow**

  * This has to match the [capture delay](https://docs.adyen.com/online-payments/capture) that you set in the Adyen [Customer Area](https://ca-test.adyen.com/). 

  > If you set Capture Delay to manual, set Immediate capture flow to False. Otherwise, set Immediate capture flow to True. 

  To set the capture delay in the Adyen [Customer Area](https://ca-test.adyen.com/):

   1. Log in to your Adyen [Customer Area](https://ca-test.adyen.com/).
   1. Go to Account > Settings.
   1. In the Capture Delay drop-down menu, select one of the following: 
     *  immediate if you want payments to be captured immediately after authorisation (this is the default setting).
the number of days between authorisation and automatic capture.
     *  manual if you want to capture all payments manually from the SAP back office.
   4. Select Submit. 

**Allowed Credit Card Types**

 * Select which credit card types you want to allow in the checkout form. You also need to enable these credit card types in the Adyen [Customer Area](https://ca-test.adyen.com/).  

**Recurring contract type**

 * Select the [type of recurring transactions](https://docs.adyen.com/online-payments/tokenization/create-and-use-tokens) that you want to enable. Possible values:
    * RECURRING  – Enable stored payment methods for shopper-not-present transactions.
    * ONECLICK – Enable stored payment methods for shopper-present transactions. For credit cards, the shopper needs to enter their CVC/CVV to complete the payment.
    * RECURRING,ONECLICK – Enable stored payment methods for both shopper-present and shopper-not-present transactions.

**Adyen Test mode**

  * Select True if you are using the Adyen test environment, and False if you are using the Adyen live environment.

**Enable Guest Checkout Tokenization**

  * Select True if you want to enable tokenization of card payment details of guest users. Default is false.


### API settings
For authenticating API requests from your SAP back office, you need to set up an API key. 

You first need to set up an API key in your Adyen [Customer Area](https://ca-test.adyen.com/):

1. Log in to your [Customer Area](https://ca-test.adyen.com/).
1. Go to Developers > API credentials, and select the API credential username for your integration, for example ws@Company.[YourCompanyAccount].
1. Under Server settings > Authentication select the API key tab.
1. Select Generate API key.
1. Select the copy icon  and store your API key securely in your system.
1. Select Save changes.

Then fill out the following fields in your SAP back office:

**API Endpoint URL Prefix**

* Enter the URL prefix [random]-[company name] from your Adyen live [Customer Area](https://ca-live.adyen.com/) > Account > API URLs. For more information, refer to [Checkout endpoints](https://docs.adyen.com/development-resources/live-endpoints).

**Web Service User API Key**

* The API key from your Adyen [Customer Area](https://ca-test.adyen.com/).

### Client key settings

When using the plugin on versions 9.0.0 and above, you need to set up [client key](https://docs.adyen.com/development-resources/client-side-authentication) for client-side authentication. The client key is linked to your API credential and a list of domains from which we expect to get your client-side requests.

You first need to set up a client key in your Adyen [Customer Area](https://ca-test.adyen.com/):

1. Log in to your [Customer Area](https://ca-test.adyen.com/).
1. Go to Developers > API credentials, and select the credential username for your integration, for example ws@Company.[YourCompanyAccount].
1. Under Client settings > Authentication select the Client key tab.
1. Select Generate client key.
1. Select the copy icon  and store your client key securely in your system.
1. Under Add allowed origins, enter your [domains](https://docs.adyen.com/development-resources/client-side-authentication#allowed-origins) and select Add.
1. Select Save changes.

Then fill out the following field in your SAP back office:

**Web Service User Client Key**	

  * The client key from your Adyen [Customer Area](https://ca-test.adyen.com/).

Additional data in API response settings
To process the response received from Adyen, you need to configure your merchant account to include additional data in the API response.

1. Log in to your [Customer Area](https://ca-test.adyen.com/) with your merchant-level account.
1. Go to Developers > API URLs.
1. In the Additional data in API response section, select the following fields:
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
1. Select Developers > Webhooks.
1. Select + Webhook.
1. Under Recommended webhooks > Standard notification select Add.
1. Select the toggle to make the standard notification Enabled.
1. Select the edit icon  for Server configuration.
1. Enter:
   * URL: Your website URL followed by adyenv6notification/adyen/v6/notification/[SiteId]/json.
   * Method: JSON
   * SSL Version: TLSv1.2
   * Select Apply.
8. Under Security > Basic authentication, select the edit icon . Enter your server's username and password. Select Apply.
9. Select Save changes.

Then fill out the following fields in your SAP back office:


**Server Communication HTTP Basic username**
The username for notifications from your Adyen [Customer Area](https://ca-test.adyen.com/).
**Server Communication HTTP Basic password**
The password for notifications from your Adyen [Customer Area](https://ca-test.adyen.com/).

Test notifications
To test whether notifications have been configured correctly: 

1. Log in to your [Customer Area](https://ca-test.adyen.com/).
1. Select Developers > Webhooks.
1. Select the edit icon  for the webhook you wish to test.
1. Select Test configuration.
1. Select the notifications you want to test.
1. Select Test to run the test. You can use the  icon to see the details of the test notification that was sent.

### Point of sale (POS) settings
To configure the add-on for in-person payments, fill out the following fields in your SAP back office:



**POS Merchant Account**
The name of your Adyen merchant account for which the point of sale transactions will be processed. You can find this in the upper-right corner of your [Customer Area](https://ca-test.adyen.com/). This can be the same merchant account that you added under Account settings.

**POS API Key**
The API key associated with your merchant account for point of sale. For instructions on how to find this, refer to [API settings](https://github.com/e2y/adyen/wiki/Installation-Instructions#api-settings).

**POS Store ID**
The ID of your store for processing point of sale payments. To find this, log in to your [Customer Area](https://ca-test.adyen.com/) with your merchant account, and go to Point of sale > Stores.

**Recurring contract type**
If you want to save the payment details of an in-store shopper, you need to choose the type of recurring contract that you want to use:
* NONE – Do not enable stored payment methods.
* RECURRING – Enable stored payment methods for shopper-not-present transactions.
* ONECLICK – Enable stored payment methods for shopper-present transactions. For credit cards, the shopper needs to enter their CVC/CVV to complete the payment.
* RECURRING,ONECLICK – Enable stored payment methods for both shopper-present and shopper-not-present transactions.

To find the payment receipt for a point-of-sale transaction:

1. Log in to your SAP back office.
1. Go to the Orders section, and click on the transaction.
1. Go to the PAYMENT AND DELIVERY tab, and select PaymentInfo.
1. This opens a new window containing the POS Receipt field.



### **Boleto**
To accept [Boleto](https://docs.adyen.com/payment-methods/boleto-bancario) payments:

1. In your SAP back office, go to the Advanced Settings section.
1. Set Enable Boleto to True.

### **PayPal**
To accept [PayPal](https://docs.adyen.com/payment-methods/paypal) payments, you need to add your PayPal Merchant ID to your configuration:

1. Follow the steps in [Obtaining your PayPal Merchant ID](https://docs.adyen.com/payment-methods/paypal/web-component#paypal-merchant-id) to find your PayPal Merchant ID.
1. In your SAP back office, go to the Advanced Settings section.
1. In the PayPal Merchant ID field, enter your ID.


## Set up the OCC extension

The Adyen payments add-on supports SAP Omni Commerce Connect (OCC) V2 through [com.adyen.v6.facades.AdyenCheckoutFacade](https://github.com/Adyen/adyen-hybris/blob/develop/adyenv6core/src/com/adyen/v6/facades/AdyenCheckoutFacade.java).

With this integration, you can accept:

* [Credit cards](https://docs.adyen.com/payment-methods/cards), including [shopper-present recurring payments](https://docs.adyen.com/online-payments/tokenization/create-and-use-tokens) and [installments](https://docs.adyen.com/payment-methods/cards/credit-card-installments)
* [Boleto](https://docs.adyen.com/payment-methods/boleto-bancario)
The add-on supports the following methods:

**Return the stored cards associated with the shopping cart**
* OCC controller: UsersController.getPaymentInfos
* Endpoint: GET /{USER_ID}/paymentdetails

Internally, this calls the following method:

  >
      PaymentDetailsListWsDTO getPaymentDetails(String userId) throws IOException, ApiException;

**Receive and store payment details**
  * OCC controller: CartsController.addPaymentDetails
  * Endpoint: POST /{CART_ID}/paymentdetails

Depending on the payment method, you may need to pass some additional parameters:

  * **Credit cards**: Encrypted cardholder data. For more information, refer to [Cards](https://docs.adyen.com/payment-methods/cards).
  * **Stored cards**: The recurringDetailReference, the shopperReference, and the encrypted CVC. For more information, refer to [Create and use tokens](https://docs.adyen.com/online-payments/tokenization/create-and-use-tokens).
  * **Installments**: The number of installments. For more information, refer to [Credit cards](https://docs.adyen.com/payment-methods/cards/credit-card-installments).
  * **Boleto**: The social security number. For more information, refer to [Boleto](https://docs.adyen.com/payment-methods/boleto-bancario).

For example, to make an installments payment and store credit card details, submit a POST /{CART_ID}/paymentdetails request, providing:

```elixir
{
   "encryptedCardNumber": "adyenjs_0_1_1 ...",
   "encryptedExpiryMonth": "adyenjs_0_1_1 ...",
   "encryptedExpiryYear": "adyenjs_0_1_1 ...",
   "encryptedSecurityCode": "adyenjs_0_1_1 ...",
   "installments": "10",
   "saveCardData": true,
   "accountHolderName": "ABC",
   "cardNumber": "4111111111111222",
   "expiryMonth": "03",
   "expiryYear": "2030",
   "cardType" : {"code": "visa"},
   "adyenPaymentMethod": "adyen_cc",
   "billingAddress" : {
     "titleCode": "mr",
     "firstName": "Joao",
     "lastName": "Paulo",
     "line1": "Rua Luiz Fernandes",
     "town": "SJC",
     "postalCode": "12236750",
     "country": {"isocode": "BR"},
     "shippingAddress": true,
     "region" : {
      "countryIso" : "BR",
      "isocode": "SP",
      "name": "Sao Paulo"
     }
   }
 }
```

Internally, this calls the following method:

 > 
    PaymentDetailsWsDTO addPaymentDetails(PaymentDetailsWsDTO paymentDetails, DataMapper dataMapper);

**Place an order using stored payment details**

After storing payment information using the above methods, you can place an order:

  * OCC controller: OrdersController.placeOrder
  * Endpoint: POST /users/{USER_ID}/orders

Internally, this calls the following method:

  >
      OrderData authorisePayment(CartData cartData) throws Exception;

After a successful response from the Adyen API, the system registers the payment response on the cart/order level. It returns an instance of `OrderWSDT`O obtained from `OrderData` of the placed order.

For Boleto, the response contains the URL to the PDF, the Base64 encoded data, the expiration date, and the due date.


### Set up the notification extension
If you want to receive Adyen notifications, add the following Adyen extension to the config/localextensions.xml file:

   >
       <extension dir="${HYBRIS_BIN_DIR}/custom/adyen-hybris/adyenv6notification"/>

After you have added the notification extension, [set up notifications in your Adyen Customer Area](https://github.com/e2y/adyen/wiki/Installation-Instructions#server-notification-settings).



## Go-live checklist
Follow this checklist before you start accepting live payments.

The setup from your test environment is not copied over to your live environment, so you need to configure live settings for:

  * [Account](https://github.com/e2y/adyen/wiki/Installation-Instructions#account)
  * [Finance](https://github.com/e2y/adyen/wiki/Installation-Instructions#finance)
  * [Risk and compliance](https://github.com/e2y/adyen/wiki/Installation-Instructions#risk-and-compliance)
  * [API communication](https://github.com/e2y/adyen/wiki/Installation-Instructions#api-communication)
  * [Notification webhooks](https://github.com/e2y/adyen/wiki/Installation-Instructions#notification-webhooks)

After you have configured your [live Customer Area](https://ca-live.adyen.com/) and the SAP back office, [test your integration by making real payments](https://github.com/e2y/adyen/wiki/Installation-Instructions#end-to-end-testing).

### Account
**Set up your live account structure**
  * [Create additional merchant accounts](https://docs.adyen.com/account/manage-account-structure#request-merchant-account) if needed for your business.

**Give team members access to the live environment**

  * [Create a separate user](https://docs.adyen.com/account/users#create) for each team member who needs to access your [live Customer Area](https://ca-live.adyen.com/).
  * Give each user the [roles](https://docs.adyen.com/account/user-roles) and account access required to perform their tasks.
  * [Set up system messages](https://docs.adyen.com/account/system-messages) to be notified of important events such as chargebacks.
  * Consider setting up [two-factor authentication](https://docs.adyen.com/account/two-factor-authentication) for increased security.

**Set up payment methods**

The add-on renders the payment methods based on what is enabled in your [Customer Area](https://ca-live.adyen.com/).
  * [Add all the payment methods](https://docs.adyen.com/payment-methods#add-payment-methods-to-your-account) that you want to offer to your shoppers.
  * Check that the payment methods are rendered in the correct order in your checkout. You can change the order of local payment methods in your [Customer Area](https://ca-live.adyen.com/) > Settings > Checkout settings.
  * Make sure that payments appear correctly on the shopper's bank statement. To make any adjustments to the shopper statement, contact our [Support Team](https://www.adyen.help/hc/en-us/requests/new?ticket_form_id=360000705420).
  * Make sure that the [capture flow is configured correctly](https://github.com/e2y/adyen/wiki/Installation-Instructions#account-settings) in your [live Customer Area](https://ca-live.adyen.com/), and in the SAP back office.

### Finance
**Receive payouts from Adyen**
  * [Add information about the bank accounts](https://docs.adyen.com/account/manage-payout-account-details) where you want to receive the payouts from Adyen, if you haven't done so [as part of your application](https://docs.adyen.com/get-started-with-adyen/application-requirements#bank-statement).
  * [Review and change how you get paid](https://docs.adyen.com/account/getting-paid#change-how-you-get-paid), if required.


**Use reports for reconciliation**
  * Set up [automatic generation of reports](https://docs.adyen.com/reporting/automatically-get-reports).
  * Use the [Settlement details report](https://docs.adyen.com/reporting/settlement-detail-report) to reconcile your accounts on a transaction level.
  * Consider [automating your reconciliation process](https://docs.adyen.com/reporting/settlement-reconciliation).


#### **(Optional) Set up a Reserve**
  * Consider setting up a [Reserve](https://docs.adyen.com/account/balances#reserve): this is used for refunds and other operational expenses in case of insufficient [in-process funds](https://docs.adyen.com/account/balances#balances-overview).
### Risk and compliance
Risk webinar

By default, your Adyen account has a risk profile based on industry standards.

  * Review and [customize](https://docs.adyen.com/risk-management) your risk profile.
  * [Set up system messages](https://docs.adyen.com/account/system-messages) about [Fraudulent Payments (NOF)](https://docs.adyen.com/risk-management/understanding-disputes/dispute-process-and-flow#dispute-process) and [Chargebacks (NOC)](https://docs.adyen.com/risk-management/understanding-disputes/dispute-process-and-flow#dispute-process).
  * Make sure that you know how risk rules are triggered, for example by making a payment where the billing address is different from the delivery address, or using different email addresses with the same IP address.

>To learn more about risk management with Adyen, [sign up for an upcoming webinar](https://www.adyen.com/education).

**3D Secure**

Note that for Visa and Mastercard, the enrollment for [3D Secure](https://docs.adyen.com/online-payments/3d-secure) can take up to seven days. This means that you might not be able to offer [3D Secure](https://docs.adyen.com/online-payments/3d-secure) to your shoppers immediately after your [live Customer Area](https://ca-live.adyen.com/) has been activated.

 * Configure your own rules for [Dynamic 3D Secure](https://docs.adyen.com/risk-management/dynamic-3d-secure), to have more control over which transactions are processed with [3D Secure](https://docs.adyen.com/online-payments/3d-secure).

**Compliance**

When using our SAP Commerce add-on, you need to assess your PCI DSS compliance according to the [Self-Assessment Questionnaire A (SAQ A)](https://docs.adyen.com/development-resources/pci-dss-compliance-guide?tab=client_side_encryption_3).

### API communication
  * Set up [API credentials](https://github.com/e2y/adyen/wiki/Installation-Instructions#api-settings) in your [live Customer Area](https://ca-live.adyen.com/), and in the SAP back office.
  * Make sure your live API credentials have the following [permissions](https://docs.adyen.com/development-resources/api-credentials#api-permissions):
     * Merchant PAL webservice role
     * Merchant Recurring role
     * Checkout webservice role
     * Checkout encrypted cardholder data
### Notification webhooks
  * [Configure server notification settings](https://github.com/e2y/adyen/wiki/Installation-Instructions#server-notification-settings) in your [live Customer Area](https://ca-live.adyen.com/), and in the SAP back office.
  * Check that you're receiving all [notification types](https://docs.adyen.com/development-resources/webhooks/understand-notifications#event-codes) needed for your integration.
  * To [prevent notifications being queued](https://docs.adyen.com/development-resources/webhooks/best-practices#queued-notifications), make sure that you [accept all notifications](https://docs.adyen.com/development-resources/webhooks#accept-notifications).
  * The add-on has a scheduled job that handles the notifications. To test that this is working correctly:
    1. In your [Customer Area](https://ca-live.adyen.com/), go to Developers > Webhooks.
    1. Next to Standard Notification, select the edit webhook icon .
    1. Under Test Notifications, toggle which notifications you want to test.
    1. Select Test Configuration.
    1. If the notification is working correctly, you will see an Output: [accepted] and ResponseCode: 200.

### End-to-end testing
To make sure your integration can handle the entire [payment lifecycle](https://docs.adyen.com/account/payments-lifecycle) with real payment details, you need to test possible scenarios with real payment details.

> Payments with real details incur fees. To have enough funds available for refunds, consider setting up a [Reserve](https://github.com/e2y/adyen/wiki/Installation-Instructions/_edit#optional-set-up-a-reserve).

  * For each payment method that you offer, make a successful payment using real details.
  * Make a payment with resultCode: Refused, for example by entering incorrect card details.
  * Make a payment with refusalReason: FRAUD, by triggering multiple risk checks to achieve a risk score above 100.
  * Make a [refund using our API](https://docs.adyen.com/online-payments/refund#refund-a-payment), including a [partial refund](https://docs.adyen.com/online-payments/refund#refund-a-payment).

**Capture**
  * If using manual capture, [capture a payment](https://docs.adyen.com/account/manage-payments#capture-a-payment).
  * If using manual capture or a capture delay of 1-7 days, [cancel a payment](https://docs.adyen.com/account/manage-payments#cancel-a-payment) before it has been captured.
  * If using multiple partial captures, [capture part of the authorised amount](https://docs.adyen.com/account/manage-payments#capture-a-payment), and make sure that the remaining amount is not automatically cancelled.

**3D Secure**
  * Make a successful payment with 3D Secure authentication.
  * Make a 3D Secure payment where the shopper fails to complete the challenge.
  * Make sure that [3D Secure](https://docs.adyen.com/online-payments/3d-secure) is triggered correctly according to your [Dynamic 3D Secure](https://docs.adyen.com/risk-management/dynamic-3d-secure) settings and your [risk profile](https://docs.adyen.com/risk-management/create-and-use-risk-profiles).

## Upgrade the add-on

To stay up to date on the released fixes and features, subscribe to our [releases on GitHub](https://github.com/Adyen/adyen-hybris/releases).
We recommend that you upgrade when we have a major release, such as [11.0.0](https://github.com/Adyen/adyen-hybris/releases/tag/11.0.0).
The integration effort involved in upgrading depends on whether you have made any customizations to the add-on.

### Default integration

1. Download the latest version available on [GitHub](https://github.com/Adyen/adyen-hybris/releases).
1. Copy the files to: ${HYBRIS_BIN_DIR} > Custom > [YourHybrisInstallationFolder].
1. Verify the folder and file permissions of the copied files.
1. Install the Adyen add-on into your existing storefront template:

  >
      cd bin/platform
      . ./setantenv.sh
      ant addoninstall -Daddonnames="adyenv6b2ccheckoutaddon" -DaddonStorefront.yacceleratorstorefront="yacceleratorstorefront"
      ant clean all

5. Run a database update on the Administration Console`

### Customized integration

1. Extract any custom code you have added to the add-on.
1. Download the latest version available on [GitHub](https://github.com/Adyen/adyen-hybris/releases).
1. Copy the files to: ${HYBRIS_BIN_DIR} > Custom > [YourHybrisInstallationFolder].
1. Verify the folder and file permissions of the copied files.
1. Install the Adyen add-on into your existing storefront template:

  >
      cd bin/platform
      . ./setantenv.sh
      ant addoninstall -Daddonnames="adyenv6b2ccheckoutaddon" -DaddonStorefront.yacceleratorstorefront="yacceleratorstorefront"
      ant clean all

6. Run a database update on the Administration Console
7. Check if the custom code is compatible with the new version and apply any changes if needed.

## Extra Configuration Steps for India Merchants

Merchants accepting payments in India have to make changes to the following configuration:

1. In BackOffice, go to Base Commerce \> Base store, and select the store that will accept payments from India, then open Adyen tab.
2. Set Adyen Test mode field to False.
3. In the Region dropdown menu, select "IN".
4. Replace test credentials with live credentials.
5. Set the API Endpoint URL Prefix with the Indian Live URL prefix and the company name (e.g. 1797a841fbb37ca7-AdyenDemo).


