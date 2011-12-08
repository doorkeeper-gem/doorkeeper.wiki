By default, all access tokens expires in 2 hours. You can change this in the configuration:

``` ruby
Doorkeeper.configure do
  access_token_expires_in 4.hours
end
```