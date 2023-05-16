## Default flow
The default payment flow for SAP Commerce (Hybris) is as follows:

1. The shopper populates the cart with products and moves into the next step of the checkout funnel 
1. The shopper enters the shipment location.
1. The shopper selects the shipping method.
1. The shopper selects the payment method and billing address.
1. The shopper finishes the final review of the order and clicks the "Place oder" button
1. the payment starts, using the selected payment method.
1. After an order is placed, you can manage it using the SAP Commerce (Hybris) Order Management system.
1. The Adyen payments add-on re-implements the steps:
>1.  Payment & Billing Address
>1.  Final Review

## Checkout Image
![hybris-checkout](https://user-images.githubusercontent.com/77001184/187722982-6e0f4275-690f-471f-8fe6-4d4a6a97eb9b.png)

The add-on is designed to adapt the default B2C Accelerator checkout flow, and uses different flows for cards and for local payment methods.

## Payment flow Diagram
![hybris-checkout-flow](https://user-images.githubusercontent.com/77001184/187723038-c36b7126-30b5-400e-b290-84fb399af079.svg)
