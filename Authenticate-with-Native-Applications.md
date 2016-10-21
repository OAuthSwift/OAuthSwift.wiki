Some providers like Facebook and Dropbox support authentication by launching into their iOS app directly rather than using Safari or other web views.

iOS 9 requires your app to pre-register application schemes it intends to call.
For each provider, you’ll need to add a specific scheme to your list of allowed schemes 
- For Dropbox: dbapi-2 
- For Facebook: fbauth2

Open your YourApp-Info.plist file and add the key, LSApplicationQueriesSchemes.
Under LSApplicationQueriesSchemes, add a new item with the value dbapi-2(resp. fbauth2)
It should look like this in the source code for your Info.plist file:
```xml
<key>LSApplicationQueriesSchemes</key>
<array>
  <string>dbapi-2</string>
</array>
```
This will allow to call the native app as part of the authentication flow.

Use OAuthSwiftOpenURLExternally instance to open authorize url in the native app
```swift
oauthswift.authorizeURLHandler = OAuthSwiftOpenURLExternally.sharedInstance
```
