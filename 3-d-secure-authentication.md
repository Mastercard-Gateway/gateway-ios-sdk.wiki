# 3-D Secure Authentication
To support 3-D Secure 1.0 transactions, the Gateway SDK provides a view controller that you can use in your app to help display the 3-D Secure HTML and handle web-page redirects during the process.  Your application is responsible for checking the enrollment status using a merchant service.  If the card is enrolled, the Gateway3DSecureViewController can present that authentication data.

## Checking Enrollment Status
After updating a session with card details using the Gateway SDK, your applications should check with the gateway to see if the card is enrolled in 3-D Secure.  Not doing so could result in the payment being declined if the card is enrolled in 3-D Secure.  This is accomplished through your merchant service which calls the Gateway API to check enrollment.  At the time you are checking enrollment, you should provide a redirect url that points to your Merchant Service.

## Preforming 3-D Secure Authentication
```swift
// create the Gateway3DSecureViewController
let threeDSecureView = Gateway3DSecureViewController(nibName: nil, bundle: nil)

// Optionally, customize the presentation
threeDSecureView.title = "3-D Secure Auth"
threeDSecureView.navBar.tintColor = UIColor(red: 1, green: 0.357, blue: 0.365, alpha: 1)

// present the 3DSecureViewController
present(threeDSecureView, animated: true)
```

While the view is presenting, Provide the 3-D Secure view controller with the html body content that was received from the call to check 3-D Secure enrollment and a completion handler to handle the result.

```swift
// provide the html content and a handler
threeDSecureView.authenticatePayer(htmlBodyContent: "HTML STRING FROM CHECK ENROLLMENT") { (threeDSView, result) in
    // dismiss the 3-D Secure view controller
    threeDSView.dismiss(animated: true)

    // handle the result case
    switch result {
    case .completed(status: "<FAILED STATUS>", id: _):
        // failed authentication
    case .completed(status: _, id: let id):
        // continue with the payment for all other statuses
    case .error(let error):
        // there was an error with the 3-D Secure redirect
    case .cancelled:
        // authentication was cancelled
    }
}
```