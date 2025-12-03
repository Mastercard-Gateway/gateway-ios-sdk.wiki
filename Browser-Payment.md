# Browser Payment


* [Basic Browser Payment Transaction Lifecycle](#basic-browser-payment-transaction-lifecycle)
  * [Components](#components)
  * [Steps](#steps)
* [Configuration](#configuration)
* [Implementation](#implementation)
* [Merchant Redirect Page](#merchant-redirect-page)

## Basic Browser Payment Transaction Lifecycle

![Browser Payment Lifecycle](images/browser-payment-lifecycle.png "Browser Payment Lifecycle")


### Components
* **Merchant Mobile App:** A mobile app integrated with the Gateway Mobile SDK
* **Merchant Web Service:** A web service, hosted and maintained on the merchant's servers, which will handle sending authenticated requests to the Gateway.
* **Gateway:** An instance of your Gateway provider.
* **Gateway SDK Browser Payment Web View:** A component of the SDK that renders web pages necessary for the browser-based payment flow.
* **Hosted Payment Page:** A secure web page hosted by the payment orchestration platform that streamlines online payment processing by allowing users to enter card details or choose from multiple payment methods, then seamlessly redirects the payment response to a page hosted on the merchant’s servers.
* **Merchant Redirect Page:** A dedicated landing page that securely captures the issuer’s response data and processes it via the payment gateway, then completes the browser payment flow by executing a retrieve order API call to confirm the payment status, before seamlessly redirecting the user’s browser to the merchant’s server URL—appending the updated transaction details for further handling. See [Merchant Redirect Page](#merchant-redirect-page) below for more information.


### Steps
1. The mobile app requests a new Session from the merchant service. This is an authenticated call, meaning it requires a private API password, which is why it needs to be carried out on a secure server, rather than the mobile device.
2. The merchant service calls Create a Session on the Gateway.
3. Information about the newly created session is returned to the merchant service, including the Session Id.
4. The Session Id + the version of the API used to create it is returned back from Merchant Server to the mobile app. 
5. The mobile app initiates a request to the merchant server to retrieve the supported payment methods.
6. The merchant server invokes the Payment Option Enquiry API from the payment gateway.
7. The payment gateway responds to the merchant server with the available payment options and their supported currencies.
8. The merchant server forwards the payment options and supported currency information back to the mobile app.
9. The mobile app requests the merchant server to initiate browser payment with order detail, transactionId along with browserPaymentType and redirection URL that would be used to verify order/transaction status.
10. The merchant service calls initiate browser payment on the Gateway.
11. A browser payment status message is returned to the merchant service, including redirectHtml(browserPayment.redirectHtml) needed in the mobile SDK web view. 
12. The redirectHtml(browserPayment.redirectHtml) is then returned to the mobile app. 
13. The mobile app passes the redirectHtml (and an optional page title) to the SDK-provided GatewayBrowserPaymentController, where the user carries out authentication with their Issuer.
14. After user actions, the hosted page redirects response data to a Merchant Redirect page. Merchant Redirect Page process this data and call Retrieve Order API on Gatweay. 
15. Order Status passes back to Merchant Redirect Page using a custom URL scheme. 
16. SDK proccess the custom URL scheme data and pass back `GatewayPaymentResult` to app. App check `result` and `response.gatewayCode` to confirm the final order/transaction status.


## Implementation
To support Browser Payment transactions, the Gateway SDK provides a view controller that you can use in your app to help display the Browser Payment HTML and handle web-page redirects during the process.

```swift
// create the GatewayBrowserPaymentController
let browserPayView = GatewayBrowserPaymentController(nibName: nil, bundle: nil)

// Optionally, customize the presentation
browserPayView.title = "Browser Payment Authentication"
browserPayView.navBar.tintColor = UIColor(red: 1, green: 0.357, blue: 0.365, alpha: 1)

// present the browserPayView full screen
browserPayView.modalPresentationStyle = .fullScreen
present(browserPayView, animated: true)
```

While the view is presenting, Provide the GatewayBrowserPaymentController with the html body content that was received from the call to initiate browser payment and a completion handler to handle the result.  The Browser Payment Lifecycle will take place within the `WKWebView` contained in this view controller and a status message (or error) will be returned to the caller via the completion closure passed to the `authenticatePayer` function.

```swift
// provide the html content and a handler
browserPayView.authenticatePayer(htmlBodyContent: "HTML STRING FROM CHECK ENROLLMENT") { (paymentView, result) in
  // dismiss the Browser Payment View Controller
  paymentView.dismiss(animated: true)

  // handle the result case
  switch result {
  case .completed(gatewayResult: let response):
    // check `result` and `response.gatewayCode` to update order/transaction status
  case .error(let error)::
    // failed authentication along with error object of type `GatewayPaymentError`
  case .cancelled:
    // authentication was cancelled
  }
}
```


## Merchant Redirect Page
When browser payment completes, the Issuer's hosted payment page will redirect the phone's browser to the redirect URL provided during **Initiate Browser Payment**. For apps using the Gateway SDK, this is expected to be a URL to a page hosted by your merchant service. That page will call RetrieveOrder on Gateway internaly. The response data from this call should be placed in a mobile-specific redirect URL containing `browserpayment` and `orderResult`. The structure of that URL should be `gatewaysdk://browserpayment?orderResult=`. This is the URL pattern that signals to the SDK that broswer payment is complete and the result has been processed. The SDK will then deliver the message back to the app thru the appropriate callback method.
