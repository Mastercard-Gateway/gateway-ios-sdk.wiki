# Gateway iOS SDK Documentation

* [Basic Transaction Lifecycle](#basic-transaction-lifecycle)
  * [Components](#components)
  * [Steps](#steps)
* [Implementation](#implementation)
* [3-D Secure Authentication](#3-d-secure-authentication)
* [Browser-Payment(Hosted Payment) wiki page](browser-payment)
* [Apple Pay](#apple-pay)
* [Tokenization](#tokenization)

## Basic Transaction Lifecycle

![Payment Flow](images/payment-flow.png "Payment Flow")


### Components

* **Merchant Mobile App:** A mobile app integrated with the Gateway Mobile SDK
* **Merchant Web Service:** A web service, hosted and maintained on the merchant's servers, which will handle sending authenticated requests to the Gateway.
* **Gateway:** An instance of your Gateway provider.


### Steps

1. The mobile app requests a new Session from the merchant service. This is an authenticated call, meaning it requires a private API password, which is why it needs to be carried out on a secure server, rather than the mobile device.
2. The merchant service calls Create a Session on the Gateway.
3. Information about the newly created session is returned to the merchant service, including the Session Id.
4. The Session Id + the version of the API used to create it is returned back to the mobile app. Updating the session with card details must use the same Gateway API version number that created it.
5. Card information is collected from the card holder and sent directly to the Gateway using the SDK method provided.
6. A success / fail message is returned to the app in the appropriate callback method.
7. The app then requests to complete the transaction with the merchant service.
8. The merchant service performs the appropriate transaction operation with the Gateway.
9. The Gateway returns the summary of the transaction attempt to the merchant service.
10. The success / fail status is returned to the mobile app.


## Implementation

Using an existing Session Id, you may pass card information directly to the `Gateway` object:

```swift
var request = GatewayMap()
request[at: "sourceOfFunds.provided.card.nameOnCard"] = "<#name on card#>"
request[at: "sourceOfFunds.provided.card.number"] = "<#card number#>"
request[at: "sourceOfFunds.provided.card.securityCode"] = "<#security code#>"
request[at: "sourceOfFunds.provided.card.expiry.month"] = "<#expiration month#>"
request[at: "sourceOfFunds.provided.card.expiry.year"] = "<#expiration year#>"

gateway.updateSession("<#session id#>", apiVersion: <#Gateway API Version#>, payload: request) { (result) in
  switch result {
  case .success(let response):
    print(response.description)
  case .error(let error):
    print(error)
  }
}
```

## 3-D Secure Authentication

3-D Secure Authentication provides an extra layer of security by requiring card holders to authenticate a transaction with their card issuer. The SDK supports 3DS 1.0 by providing a web view to help complete the authentication process.

For more information, visit the [3-D Secure Authentication wiki page](3d-secure-authentication)

## Browser base Payment (Hosted Payment)

A browser-based payment (also called a web payment or hosted payment) is a type of online payment flow that happens entirely through a web browser. The payment form or checkout is loaded in the browser on a secure hosted page provided by a payment gateway like Ottu, Stripe, or PayPal.

For more information, visit the [Browser-Payment(Hosted Payment) wiki page](browser-payment)

## Apple Pay

As an alternative to collecting payment card details using fields, your app may also use Apple Pay to collect card details.

for more information, visit the [Apple Pay wiki page](apple-pay)

## Tokenization

The SDK provides support to update a Session with card information, and you can use that Session to perform several operations with the Gateway. Tokenization provides a way to retain a card on file, and can be performed on your server with a valid Session. To use the mobile SDK to facilitate creating a card token, follow these steps:

1. Create and Update a Session using the SDK as illustrated in steps 1 - 6 above.
2. Return the Session Id to your server and call the Create or Update Token method on the Gateway with your private API credentials.
3. A token id is returned and can be retained on your servers as a card-on-file.
