***
Back to [[Auth User]]<br>
Back to [[Zume apps API]]<br>
Back to [[Distribute content]]<br>
Back to [[Zume architecture home]]
***

Authorization code is probably the most used flow. It basically consists of an exchange of an `authorization` token for an `access token`. For more detailed info, check out the [RFC spec here](http://tools.ietf.org/html/rfc6749#section-4.1)

The first step is to register your client app.

### Registering the client

Once you have doorkeeper up and running, set up a new client in `/oauth/applications/new`. For testing proposes, you should fill in the redirect URI field with `urn:ietf:wg:oauth:2.0:oob`. This will tell doorkeeper to display the authorization code instead of redirecting to a client application (that you don't have now).

You can change this behaviour by changing the `test_redirect_uri` config in the doorkeeper initializer.

### Requesting authorization

To request the authorization token, you should visit the `/oauth/authorize` endpoint. You can do that either by clicking in the link to the authorization page in the app details or by visiting manually the URL:

```
http://localhost:3000/oauth/authorize?client_id=YOUR_CLIENT_ID&redirect_uri=urn:ietf:wg:oauth:2.0:oob&response_type=code
```

Once you are there, you should sign in and click on `Authorize`. You'll see this page:

![gpoy](https://www.evernote.com/shard/s57/sh/6194cd58-ec90-4712-89a2-ca94d64aa918/2da49bed7503838fa03866e232a95bc2/res/b2ea7a22-cf97-4709-9a09-8c2e68522cd4/skitch.png)

### Requesting the access token

To request the access token, you should use the returned code and exchange it for an access token. To do that you can use any HTTP client. In this case, I used `rest-client`:

```ruby
parameters = 'client_id=THE_ID&client_secret=THE_SECRET&code=RETURNED_CODE&grant_type=authorization_code&redirect_uri=urn:ietf:wg:oauth:2.0:oob'
RestClient.post 'http://localhost:3000/oauth/token', parameters

# The response will be
{
 "access_token": "de6780bc506a0446309bd9362820ba8aed28aa506c71eedbe1c5c4f9dd350e54",
 "token_type": "bearer", 
 "expires_in": 7200,
 "refresh_token": "8257e65c97202ed1726cf9571600918f3bffb2544b26e00a61df9897668c33a1"
}
```

You can now make requests to the API with the access token returned.

***
Back to [[Auth User]]<br>
Back to [[Zume apps API]]<br>
Back to [[Distribute content]]<br>
Back to [[Zume architecture home]]
***