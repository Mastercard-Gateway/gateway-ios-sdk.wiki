To support 3-D Secure 1.0 transactions, the Gateway SDK provides a view controller that you can use in your app to help display the 3-D Secure HTML and handle web-page redirects during the process.

```swift
// create the Gateway3DSecureViewController and present
let threeDSecureView = Gateway3DSecureViewController(nibName: nil, bundle: nil)
present(threeDSecureView, animated: true)

// Optionally, customize the presentation
threeDSecureView.title = "3-D Secure Auth"
threeDSecureView.navBar.tintColor = UIColor(red: 1, green: 0.357, blue: 0.365, alpha: 1)

// provide the html content and a handler
threeDSecureView.authenticatePayer(htmlBodyContent: "HTML STRING FROM CHECK ENROLLMENT") { (authView, result) in
    authView.dismiss(animated: true)
    switch result {
    case .completed(status: "<FAILED STATUS>", id: _):
        // failed authentication
    case .completed(status: _, id: let id):
        // continue with the payment for all other statuses
    default:
        // authentication was cancelled
    }
}
```