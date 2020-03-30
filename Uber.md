# Uber settings

<a data-flickr-embed="true"  href="https://www.flickr.com/photos/dongriat/20900068281/in/datetaken/" title="uber redirect url"><img src="https://farm1.staticflickr.com/570/20900068281_a3cceee1e6_c.jpg" width="800" height="365" alt="uber redirect url"></a><script async src="//embedr.flickr.com/assets/client-code.js" charset="utf-8"></script>

# OAuth

```
let oauthswift = OAuth2Swift(
    consumerKey:    Uber["consumerKey"]!,
    consumerSecret: Uber["consumerSecret"]!,
    authorizeUrl:   "https://login.uber.com/oauth/authorize",
    accessTokenUrl: "https://login.uber.com/oauth/token",
    responseType:   "code",
    contentType:    "multipart/form-data"
)
let state: String = generateState(withLength: 20) as String
let redirectURL = "https://oauthswift.herokuapp.com/callback/uber".stringByAddingPercentEncodingWithAllowedCharacters(.URLHostAllowedCharacterSet())
oauthswift.authorizeWithCallbackURL( NSURL(string: redirectURL!)!, scope: "profile", state: state, success: {
    credential, response, parameters in
    self.showAlertView("Uber", message: "oauth_token:\(credential.oauth_token)")
    }, failure: {(error:NSError!) -> Void in
        print(error.localizedDescription)
})
```

Add `contentType: "multipart/form-data"`