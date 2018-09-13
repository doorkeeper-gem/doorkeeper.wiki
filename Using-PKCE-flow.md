## Links to specification:

* [RFC 7636 - Proof Key for Code Exchange by OAuth Public Clients](https://tools.ietf.org/html/rfc7636)
* [PKCE for OAuth 2.0](https://oauth.net/2/pkce/)

## reason for **PKCE**

On mobile apps common practice was: Usage of one hardcoded client_id and secret for all app installations on any device. By design this kind of client cannot be confidential. Mobile apps can be decompiled. Although there are some techniques to hide the secret and make it harder to reconstruct it - the secret is never really safe.

### The attack vector **PKCE** secures for:

App A is developed by trusted source. Its redirect uri may be something like: my-own-app://back-from-oauth
It implements the standard authorization code grant. It registers to my-own-app://back-from-oauth

App B is developed by some harmful Hacker who decompiled App A and received client_id and secret. It registers to my-own-app://back-from-oauth, too. Somehow this Hacker gets a user of App A to install App B, too. When the user now starts App A and has to login again - after the redirect App B opens (current Android Versions now ask which app has to be opened - not so for iOS and old Android versions still on the market), gets the authorization code and can do a token request to make a valid access token out of it.

### How can **PKCE** prevent this?

**PKCE** modifies the standard authorization code grant. Before starting the authorization code grant, a random string called _code_verifier_ is generated using the characters: [A-Z] / [a-z] / [0-9] / "-" / "." / "_" / "~", with a minimum length of 43 characters and a maximum length of 128 characters. Additionally to the _code_verifier_ a _code_challenge_ is created. Doorkeeper supports two code_challenge_methods to generate the _code_challenge_. With _code_challenge_method_ "plain" the _code_challenge_ is the same as the _code_verifier_. With _code_challenge_method_ "S256" the _code_challenge_ is the SHA256 Hashvalue of the _code_verifier_ url safe base64 encoded (without trailing "=" - compare to: https://tools.ietf.org/html/rfc7636#appendix-A)

Now when the mobile app redirects into the browser to https://<doorkeeper-app>/oauth/authorize, add two parameters. Next to _client_id_, _redirect_uri_, _response_type=code_, _scope_ or _state_, you add now _code_challenge_ and _code_challenge_method_. Remember: doorkeeper supports the two methods "plain" and "S256". We do not recommend to use plain.
When your app opens after the redirect to the redirect_uri and the app got the _authorization_code_, add another parameter to your token request. Next to _code_, _client_id_ or _grant_type_, you add the _code_verifier_ to your /oauth/token POST request. Doorkeeper will now use the already known _code_challenge_method_ to create its own _code_challenge_ from _code_verifier_ - and compare it to the already stored _code_challenge_ from /oauth/authorize request. If they do not match, you get an error message to have done an _invalid_request_.

If now App B receives the authentication code, it cannot request a token for it, since it cannot know the nonce that was created only for this one request.