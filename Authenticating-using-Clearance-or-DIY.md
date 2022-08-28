If you are not using devise/warden - and using clearance/DIY, you won't have access to a `current_user` helper.  You'll need to access the authenticated user through the session (or the `env` variable if you're using Clearance >= `0.13.0`).

# Clearance Example

The follow example uses the `env` variable to get the authenticated user.

`config/initializers/doorkeeper.rb`

```ruby
resource_owner_authenticator do
  @user = env[:clearance].current_user
   
  unless @user
    session[:return_to] = request.fullpath
    redirect_to(sign_in_url)
  end
  
  @user
end
```

`app/views/layouts/doorkeeper.html.erb`

```erb
<html>
  ...
  <div id="current_user"><%= @user.username %></div>
  ...
</html>
```

# DIY Example
( This is from my SO Question here : https://stackoverflow.com/questions/73515746/how-to-implement-doorkeepers-authorization-code-flow-with-diy-auth/73516664#73516664  - feel free to delete this if it's wrong, but ideally update the SOQ with the right approach )

If you're using the session or cookies to store login information, you won't be able to access them in the `resource_owner_authenticator` block using the default `Doorkeeper::TokensController` controller because it inherits from `ActionController::Metal` and does not include the appropriate middleware. 

Instead, configure Doorkeeper to use `ActionController::Base` for the `base_metal_controller`

```ruby
base_metal_controller 'ActionController::Base'
```

By default, `ActionContoller::Base` will required CRSF protection, which we don't need for this endpoint. To avoid the `ActionController::InvalidAuthenticityToken (Can't verify CSRF token authenticity.):` error, re-route the tokens endpoint to your own controller by editing routes.rb:

```ruby
use_doorkeeper do
  controllers tokens: 'oauth/access_tokens'
end
```

Create your new controller inheriting from the real TokensContoller and add skip_forgery_protection to allow it to work for OAuth.

```ruby
class Oauth::AccessTokensController < Doorkeeper::TokensController
  skip_forgery_protection
end
```

You should now be able to access session and cookies within the resource_owner_authenticator block and correctly find your user data.