Some API does'nt accept custom url scheme (ex: myapp://) into callback URL (ex: Linkedin oauth v2), only http is accepted

# Two solutions
## HTTP Redirect
Use an URL with http scheme, which redirect to your custom one  

The demo use a web app for 'oauth-swift' URL scheme : 
http://oauthswift.herokuapp.com/callback/{path?query} which redirect to oauth-swift://oauth-callback/{path?query}

Code could be found here https://github.com/dongri/oauthswift.herokuapp.com

For security reason the webserver must be your own

:warning: for provider which use fragment to send token this could failed (ex: instagram), because fragment is not send to server

## Handle a specific URL into delegate
Use an internal webview (UIWebView, WKWebView, ..) 
 - by setting a controller as oauthswift.authorize_url_handler to load web pages into the webview
 - by implementing a web view delegate (UIWebViewDelegate, WKNavigationDelegate, ..) to handle the callback url and call OAuthSwift.handleOpenURL(url)
 
Example:
```swift
extension WebViewController: UIWebViewDelegate {
func webView(_ webView: UIWebView, shouldStartLoadWith request: URLRequest, navigationType: UIWebViewNavigationType) -> Bool {

            let urlString = request.url!.absoluteString
            let redirectUri = "YOUR_URL"
            if let _ =  urlString.range(of: "\(redirectUri)?code=") {
                OAuthSwift.handle(url: request.url!)
                self.dismissWebViewController()
            }
            return true
        }
}

```