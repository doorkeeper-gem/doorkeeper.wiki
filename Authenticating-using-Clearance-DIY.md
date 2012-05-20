If you are not using devise/warden - and using clearance/DIY, you have to find the user via session or use the `current_user` helper.

Remember to save in a session the path to return after the user is completes the authentication:

```ruby
Doorkeeper.configure do
  resource_owner_authenticator do |routes|
    if user = User.find_by_id session[:user_id]
      # redirect to this path once you have correct credentials
      session[:return_to] = request.fullpath
      redirect_to(routes.sign_in_path)
    end
    user
  end
end
```