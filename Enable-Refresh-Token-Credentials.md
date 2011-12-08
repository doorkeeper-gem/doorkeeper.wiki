Refresh tokens are credentials used to obtain access tokens. For more information about how they work, check out the [OAuth 2 section about refresh tokens](http://tools.ietf.org/html/draft-ietf-oauth-v2-22#section-1.5).

## Configuration

To enable refresh tokens in your provider, go to `initializers/doorkeeper.rb` and add (or uncomment) this line:

```ruby
Doorkeeper.configure do
  # Issue access tokens with refresh token (disabled by default)
  use_refresh_token
end
```

This is basically everything you need to do. From now on, your provider will be issuing refresh tokens. This means that client applications will be able to request new access tokens in case the old ones have expired.

### Doorkeeper implementation

The gem implements refresh token rotation, which means that every access token refresh request, it will issue a new refresh token. Previous tokens are invalidated (revoked). For refreshed access tokens, the scopes are identical from the previous access token.

### Flow

The flow would look like this (from OAuth spec):

```
  +--------+                                           +---------------+
  |        |--(A)------- Authorization Grant --------->|               |
  |        |                                           |               |
  |        |<-(B)----------- Access Token -------------|               |
  |        |               & Refresh Token             |               |
  |        |                                           |               |
  |        |                            +----------+   |               |
  |        |--(C)---- Access Token ---->|          |   |               |
  |        |                            |          |   |               |
  |        |<-(D)- Protected Resource --| Resource |   | Authorization |
  | Client |                            |  Server  |   |     Server    |
  |        |--(E)---- Access Token ---->|          |   |               |
  |        |                            |          |   |               |
  |        |<-(F)- Invalid Token Error -|          |   |               |
  |        |                            +----------+   |               |
  |        |                                           |               |
  |        |--(G)----------- Refresh Token ----------->|               |
  |        |                                           |               |
  |        |<-(H)----------- Access Token -------------|               |
  +--------+           & Optional Refresh Token        +---------------+
```

To understand refresh tokens better, we highly recommend to check out the spec pages about refresh token:

- http://tools.ietf.org/html/draft-ietf-oauth-v2-22#section-1.5
- http://tools.ietf.org/html/draft-ietf-oauth-v2-22#section-6
- http://tools.ietf.org/html/draft-ietf-oauth-v2-22#section-10.4

## Old versions of doorkeeper

Refresh tokens requires database changes, so check out how to migrate from old versions of doorkeeper