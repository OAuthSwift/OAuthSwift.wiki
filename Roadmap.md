# Roadmap (deprecated: see millestone)

Do not hesitate to contribute via issue or better PR.

## 0.4.8 (0.4.7 skipped)
- [x] Add TVOS support (oauth could not be supported really, no webview without prohibited code for the store)
- [x] Add unit tests
- [x] Add contributing guide
- [x] `SafariURLHandler` to handle URL into a `SFSafariViewController`
- [x] Merge OSX and iOS demo code
  - [x] Change the way to configure demo app consumer key and secret [[Demo-application]]
  - [x] Add Gitter & Facebook service into demo
- [x] Fix initialisation from stored token by setting OAuth version at object init
- [x] Fix #129 Allow to use in application extension
- [x] Fix #142 on signature if url contains query parameters (@pculligan)
- [x] Fix #140 and some errors if service return no data or no token (@pculligan, @srna, @mikeMTOL)
- [x] Fix #139 header basic password (for FitBit OAuth2)
- [x] Fix #80 allow to specify header to POST Json data and fix OAuth1 signature
- [x] Fix OAuth2 Authorization header if no token (#151 @gufo)
- [x] Add test on oauth1 signatures
- [x] Regression testing
- [x] git tag 
- [x] pod trunk push 

## 0.5.0
- [x] Fix TVOS compilation target
- [x] Fix JSON parsing to get access token when there is one parameter with only number
- [x] Fix presentation of `OAuthWebViewController` by choosing the good parent view controller

- [x] fix #81: add parameters to OAuth1 callback   (@quangbuule)
- [x] Add WatchOS support (as a proof of concept)
- [x] Allow to change dispatch queue used by HTTP request
- [x] Factorize code

Edit your code after updating :
- For OAuth1
  - you must change the callback `credential, response in` by `credential, response, parameters in` or `credential, response, _ in` 
  - `response` into callback could now be nil
- `OAuth1Swift.handleOpenURL(url:)` & `OAuth2Swift.handleOpenURL(url:)` are replaced by `OAuthSwift.handleOpenURL(url:)`

## 1.0.0
- [x] Demo : ask user consumer key and secret is not defined
- [x] More unit tests
- [x] swift 3

## Idea for next release?
- TravisCI, test coverage
- Test automatically some services
- linux compatibility

## More
- [Trello Board](https://trello.com/b/VP2bTu4f/oauthswift) *(New to Trello, please register [using this link](https://trello.com/ericmarchand3/recommend) )*
- [![Join the chat at https://gitter.im/dongri/OAuthSwift](https://badges.gitter.im/Join%20Chat.svg)](https://gitter.im/dongri/OAuthSwift?utm_source=badge&utm_medium=badge&utm_campaign=pr-badge&utm_content=badge)