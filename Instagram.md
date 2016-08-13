[Authentification doc](https://www.instagram.com/developer/authentication/)
- Instagram work only with http callback URL: [[API with only HTTP scheme into callback URL]]
- Using "Client-Side (Implicit) Authentication"
  - You must use responseType "token"
  - Also, be sure to uncheck the "Disable implicit OAuth" box or else this method will not work.
  - Access token will be got from URL fragment: http://your-redirect-uri#access_token=ACCESS-TOKEN