You want certainly store token and token secret for next application run

You can store the two `String` attributes (`oauth.client.credential.` `oauth_token` & `oauth_token_secret`) or the `OAuthSwiftCredential` which conform to `NSSecureCoding` and `Codable` protocol

You can store it into keychain, coredata, sql database, encrypted file, etc...

## Keychain

You can use one of the framework [about keychain](https://github.com/matteocrippa/awesome-swift#security)

### Sample code with [Prephirences](https://github.com/phimage/Prephirences)
```swift
let keychain = KeychainPreferences.sharedInstance
// each element
keychain["the_token_key"] = oauth.client.credential.oauth_token
keychain["the_secret_token_key"] = oauth.client.credential.oauth_token_secret
// or credential (available in 2.0.3)
keychain["the_credential_key", .archive] = oauth.client.credential
```
To retrieve it
```swift
if let token = keychain["the_token_key"] as? String {..}
if let token_secret = keychain["the_secret_token_key"] as? String {..}
// or
if let credential = keychain["the_credential_key", .Archive] as? OAuthSwiftCredential,
            token = credential.oauth_token,
     token_secret = credential.oauth_token_secret {..}
```

# Inject loaded token
```swift
oauth.client.credential.oauth_token = {your stored token}
oauth.client.credential.oauth_token_secret = {your stored secret token}
```