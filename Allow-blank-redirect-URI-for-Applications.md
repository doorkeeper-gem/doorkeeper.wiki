Starting from Doorkeeper 5.1 you can allow users to create an applications with blank redirect URI in case your server configured to allow URI-less OAuth grant flows like _Client Credentials_ or _Resource Owner Password Credentials_. 

```ruby
# config/initializers/doorkeeper.rb
Doorkeeper.configure do
  grant_flows %w[password client_credentials]
end
```

The only thing you need to do is to remove `null: false` manually in your Doorkeeper migration for `t.text :redirect_uri` column (in case you create a new application) or to generate a new migration to drop `NULL FALSE` constraint (in case you have legacy application with Doorkeeper already in use).

Doorkeeper automatically checks which grant flows you are using and validates Redirect URI only if you are configured your server to use grant flows that require it (like _Authorization code_ or _Implicit grant_).

You can completely disable this feature by adding next to your `doorkeeper.rb` initializer:

```ruby
Doorkeeper.configure do
  # ...

  allow_blank_redirect_uri false
end
```

Or you can define your custom check if need:


```ruby
Doorkeeper.configure do
  # ...

  allow_blank_redirect_uri do |grant_flows, client|
    client.superapp?
  end
end
```