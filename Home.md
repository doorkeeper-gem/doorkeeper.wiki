## About

`Doorkeeper` is an OAuth 2 provider for [Ruby on Rails](https://github.com/rails/rails) or [Grape](https://github.com/ruby-grape/grape) applications. It's built on top of Rails engines. The gem is in active development. So far it **supports all protocol flows**, but we will still improve the functionality of the gem.

More info:

- [Supported OAuth 2 features](https://github.com/applicake/doorkeeper/wiki/Supported-Features)
- [Supported Ruby & Rails versions](https://github.com/doorkeeper-gem/doorkeeper/blob/main/.github/workflows/ci.yml)
- [Official guides](https://doorkeeper.gitbook.io/guides/)

## Finding help

- [Stack overflow questions tagged as doorkeeper](http://stackoverflow.com/questions/tagged/doorkeeper)
- [How to's / Tutorials](#how-tos--tutorials)

## See it in action

### Demo app

We've built a simple provider demo using Devise. Check it out [here](https://github.com/applicake/doorkeeper-provider-app).

### Screencast @ railscasts.com

![railscasts](http://railscasts.com/static/episodes/stills/353-oauth-with-doorkeeper.png)

[#353: OAuth with Doorkeeper](http://railscasts.com/episodes/353-oauth-with-doorkeeper)

For more example applications, see this [page in the wiki](https://github.com/applicake/doorkeeper/wiki/Example-Applications).

## Upgrading

Doorkeeper is in constant development and things change fast! Check out the [upgrade guide](https://github.com/applicake/doorkeeper/wiki/Migration-from-old-versions) for more information.

## How to's / Tutorials

- [Rails API authentication with Devise and Doorkeeper](https://medium.com/@khokhanijignesh29/rails-api-doorkeeper-devise-4212115c9f0d)
- [How to implement Rails API authentication with Devise and Doorkeeper](https://rubyyagi.com/rails-api-authentication-devise-doorkeeper/)
- [OAuth Implicit Grant with Grape, Doorkeeper and AngularJS](https://www.monterail.com/blog/2014/oauth-implicit-grant-with-grape-doorkeeper-and-angularjs)
- [Using with `protected_attributes` gem](https://github.com/doorkeeper-gem/doorkeeper/wiki/Using-protected_attributes-in-Rails-4)
- [Using ActionController::Metal with doorkeeper](https://github.com/applicake/doorkeeper/wiki/ActionController::Metal-with-doorkeeper)
- [Interacting as an OAuth client with Doorkeeper](https://github.com/doorkeeper-gem/doorkeeper/wiki/Interacting-as-an-OAuth-client-with-Doorkeeper)
- [Passing parameters from a devise client to doorkeeper (like locale)](https://github.com/doorkeeper-gem/doorkeeper/wiki/Passing-parameters-from-a-devise-client-to-doorkeeper-(like-locale))
- [Auto Sign Up after registration](https://github.com/doorkeeper-gem/doorkeeper/wiki/Auto-sign-up-after-registration)
- [Using scopes](https://github.com/applicake/doorkeeper/wiki/Using-Scopes)
- [Using with Grape](https://github.com/doorkeeper-gem/doorkeeper/wiki/Grape-integration)
- [Grape + Doorkeeper + Swagger](https://github.com/sethherr/grape-doorkeeper)
- [Doorkeeper Omniauth OAuth Client @ GoRails](https://gorails.com/episodes/doorkeeper-omniauth-oauth-client)
- [Doorkeeper and ActionCable](https://github.com/doorkeeper-gem/doorkeeper/wiki/Doorkeeper-and-ActionCable)
- [Using PKCE flow](https://github.com/doorkeeper-gem/doorkeeper/wiki/Using-PKCE-flow)
- [Play with Doorkeeper & Omniauth/OAuth2. Part 1.](http://jetrockets.pro/blog/protocol-oauth2-let-s-play-with-doorkeeper-omniauth-oauth2)
- [Setting Up OAuth in an Ember/Rails App](https://codingitwrong.com/2018/03/12/setting-up-oauth-in-an-ember-rails-app.html)
- [Creating an OAuth Provider](https://share.atelie.software/creating-an-oauth-provider-16109c6229dd)

### Extending

- [Using OmniAuth to authenticate for Doorkeeper](http://www.polyglotprogramminginc.com/using-omniauth-to-authenticate-for-doorkeeper/)
- [Create an OmniAuth strategy for your provider](https://github.com/applicake/doorkeeper/wiki/Create-an-OmniAuth-strategy-for-your-provider)
- [Associate users to OAuth applications (ownership)](https://github.com/applicake/doorkeeper/wiki/Associate-users-to-OAuth-applications-%28ownership%29)
- [CORS - Cross Origin Resource Sharing](https://github.com/applicake/doorkeeper/wiki/%5BCORS%5D-Cross-Origin-Resource-Sharing)
- [Rate limit with Redis](https://github.com/applicake/doorkeeper/wiki/Rate-limit-with-Redis)
- [A Sane Oauth Federation Strategy With Doorkeeper in Ruby](http://www.polyglotprogramminginc.com/a-sane-oauth-federation-strategy-with-doorkeeper-in-ruby/)

### Extension projects

- ORMs
  - [doorkeeper-mongodb](https://github.com/doorkeeper-gem/doorkeeper-mongodb): Mongoid and MongoMapper support for doorkeeper
  - [doorkeeper-sequel](https://github.com/nbulaj/doorkeeper-sequel): Sequel support for doorkeeper
  - [doorkeeper-couchbase](https://github.com/acaprojects/doorkeeper-couchbase): Couchbase Support for doorkeeper
- Additional
  - [devise-doorkeeper](https://github.com/betterup/devise-doorkeeper): Devise Doorkeeper
  - [doorkeeper-jwt](https://github.com/chriswarren/doorkeeper-jwt): Doorkeeper JWT support
  - [doorkeeper-i18n](https://github.com/doorkeeper-gem/doorkeeper-i18n): Translation files for doorkeeper
  - [doorkeeper-grants_assertion](https://github.com/doorkeeper-gem/doorkeeper-grants_assertion): Assertion grant extension for Doorkeeper
  - [doorkeeper_scopes_per_flow](https://github.com/aimannajjar/doorkeeper_scopes_per_flow): Limit scopes available per flow/grant_type and specify a default one for each flow
  - [doorkeeper-openid_connect](https://github.com/doorkeeper-gem/doorkeeper-openid_connect): Implements an OpenID Connect authentication provider on top of Doorkeeper
  - [doorkeeper-device_authorization_grant](https://github.com/exop-group/doorkeeper-device_authorization_grant): OAuth 2.0 Device Authorization Grant extension for Doorkeeper

### Flows

- [Authorization Code](https://github.com/doorkeeper-gem/doorkeeper/wiki/Authorization-Code-Flow)
- [Resource Owner Password Credentials](https://github.com/applicake/doorkeeper/wiki/Using-Resource-Owner-Password-Credentials-flow)
- [Client Credentials](https://github.com/applicake/doorkeeper/wiki/Client-Credentials-flow)

### Configuration

**NOTE**: Something may be changed in new versions of the gem, so first read the main documentation or CHANGELOG.md for additional info.

- Customization:
  - [Customize tokens expiration](https://github.com/applicake/doorkeeper/wiki/Customizing-Token-Expiration)
  - [Customizing token response](https://github.com/doorkeeper-gem/doorkeeper/wiki/Customizing-Token-Response)
  - [Customizing token error response](https://github.com/doorkeeper-gem/doorkeeper/wiki/Customizing-token-error-response)
  - [Customizing the response body when unauthorized](https://github.com/applicake/doorkeeper/wiki/Customizing-the-response-body-when-unauthorized)
  - [Customizing views](https://github.com/applicake/doorkeeper/wiki/Customizing-views)
  - [Customizing routes](https://github.com/applicake/doorkeeper/wiki/Customizing-routes)
- [Enable refresh token credentials](https://github.com/applicake/doorkeeper/wiki/Enable-Refresh-Token-Credentials)
- [Using scopes](https://github.com/applicake/doorkeeper/wiki/Using-Scopes)
- [Skipping Application Authorization](https://github.com/applicake/doorkeeper/wiki/Skipping-application-authorization)
- [Changing how clients are authenticated](https://github.com/applicake/doorkeeper/wiki/Changing-how-clients-are-authenticated)
- [Authenticating using Clearance/DIY](https://github.com/applicake/doorkeeper/wiki/Authenticating-using-Clearance-or-DIY)
- [Enabling Basic authorization for access tokens](https://github.com/applicake/doorkeeper/wiki/Enable-Basic-authorization-for-access-tokens)
- [Using PostgreSQL UUIDs as primary keys with Doorkeeper](https://github.com/doorkeeper-gem/doorkeeper/wiki/Using-PostgreSQL-UUIDs-as-primary-keys-with-Doorkeeper)

### Testing

- [Testing controllers protected with doorkeeper](https://github.com/applicake/doorkeeper/wiki/Testing-protected-controllers)
- [Testing your provider with OAuth2 gem](https://github.com/applicake/doorkeeper/wiki/Testing-your-provider-with-OAuth2-gem)

You can also find [all the wiki pages here](https://github.com/doorkeeper-gem/doorkeeper/wiki/_pages).

## Contributing

All pull requests are welcome and we love them!!! If you want to contribute, please read the [guide](https://github.com/applicake/doorkeeper/wiki/Contributing)

## Some <3!

Thanks to all that contributed to the gem! Check out the awesome [list of contributors here](https://github.com/applicake/doorkeeper/graphs/contributors)!