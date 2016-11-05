To keep compatibility with objective C currently typed `Error` and `struct` cannot be used in functions signature

Failure handler take type `OAuthSwiftError` as parameters (in swift no need to cast a generic `Error`)

So there is some prefixed functions with `objc_`

```objc
[oauth objc_authorizeWithCall.... ]
```