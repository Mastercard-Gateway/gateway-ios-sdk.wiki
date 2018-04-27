# Apple Pay

As an alternative to collecting payment card details using fields, your app may also use Apple Pay to collect card details.

* [Configuring Apple Pay](#configuring-apple-pay)
* [Dislaying the Apple Pay Button](#displaying-the-apple-pay-button)
* [Constructing and using a `PKPaymentRequest`](#constructing-and-using-a-PKPaymentRequest)
* [Updating a Session with a `PKPaymentToken`](#updating-a-session-with-a-PKPaymentToken)
* [Completing an Apple Pay Transaction](#completing-an-apple-pay-transaction)

## Configuring Apple Pay

To accept payments with Apple Pay, you must first configure your app for Apple Pay.  
For more information see [Configuring Your Environment] in Apple's developer documentation.

\* When creating an Apple Pay Payment Processing Certificate be sure to use the certificate signing request (CSR) provided to you by the Gateway.

## Displaying the Apple Pay Button

Apple provides the [`PKPaymentButton`] that you may use on your app's payment screens.  

To determine if the device supports Apple Pay, use the `canMakePayments` method on [`PKPaymentAuthorizationController`].

## Constructing and using a `PKPaymentRequest`

For comprehensive information on how to construct and use a `PKPaymentRequest` see [Creating Payment Requests] in Apple's developer documentation.

## Updating a Session with a `PKPaymentToken`

After the user has authorized Apple Pay, your app needs to update the Gateway session with that payment token.  

To send the payment token to the gateway, you must first get the payment token as a String.

```swift
let tokenString = String(data: payment.token.paymentData, encoding.utf8)
```

Now, you can populate that token string into the `GatewayMap` as the `devicePayment` and specify that the token came from Apple Pay by setting the `walletProvider`.

```swift
var request = GatewayMap()
request[at: "sourceOfFunds.provided.card.devicePayment.paymentToken"] = tokenString
request[at: "order.walletProvider"] = "APPLE_PAY"
```

The `GatewayMap` for your request can now be sent to the Gateway using the `updateSession` method on the `Gateway` object.

```swift
gateway.updateSession("<#session id#>", apiVersion: <#Gateway API Version#>, payload: request) { (result) in
  switch result {
  case .success(let response):
    print(response.description)
  case .error(let error):
    print(error)
  }
}
```

## Completing an Apple Pay Transaction

Once a session has been updated with the payment token from Apple Pay, the payment can be completed from your merchant service just as any other payment is completed.  However, the `order.walletProvider` field must be set to "APPLE_PAY" when completing a payment on a session that is using Apple Pay.

[Configuring Your Environment]: https://developer.apple.com/library/content/ApplePay_Guide/Configuration.html#//apple_ref/doc/uid/TP40014764-CH2-SW1
[Creating Payment Requests]: https://developer.apple.com/library/content/ApplePay_Guide/CreateRequest.html#//apple_ref/doc/uid/TP40014764-CH3-SW2
[Authorizing Payments]: https://developer.apple.com/library/content/ApplePay_Guide/Authorization.html#//apple_ref/doc/uid/TP40014764-CH4-SW3
[Processing Payments]: https://developer.apple.com/library/content/ApplePay_Guide/ProcessPayment.html#//apple_ref/doc/uid/TP40014764-CH5-SW4
[`PKPaymentButton`]: https://developer.apple.com/documentation/passkit/pkpaymentbutton
[`PKPaymentAuthorizationController`]: https://developer.apple.com/documentation/passkit/pkpaymentauthorizationcontroller
