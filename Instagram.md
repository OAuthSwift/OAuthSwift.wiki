[Authentification doc](https://www.instagram.com/developer/authentication/)
- Instagram works only with the http callback URL: [[API with only HTTP scheme into callback URL]]
- Using "Client-Side (Implicit) Authentication"
  - You must use responseType "token"
  - Also, be sure to uncheck the "Disable implicit OAuth" box or else this method will not work.
  - The Access token will be accessed from the URL fragment: http://your-redirect-uri#access_token=ACCESS-TOKEN
    - Use the internal web web browser technique to access the token. (See the demo app on how to do it in the webview delegate). The server redirect technique won't work as the token is in a url fragment which doesn't make it into the URL when calling a server app.