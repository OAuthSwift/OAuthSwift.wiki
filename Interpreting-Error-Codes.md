First go to [OAuthSwiftError swift code](https://github.com/OAuthSwift/OAuthSwift/blob/master/Sources/OAuthSwiftError.swift)

## case retain = -10

You must keep a reference to the oauth swift object
```swift
self.oauthswift = ...
```
ie. you must retain it in memory

### why? 

because oauth swift is easiest garageable like this, and this prevent memory leak

## case requestError = -11

This error contains an other error. Could be a network error, or an error send by oauth provider.