[Authentification doc](https://www.instagram.com/developer/authentication/)
- Instagram work only with http callback URL: [[API with only HTTP scheme into callback URL]]
- Using "Client-Side (Implicit) Authentication"
  - you must use responseType "token"
  - token will be got from URL fragment: http://your-redirect-uri#access_token=ACCESS-TOKEN