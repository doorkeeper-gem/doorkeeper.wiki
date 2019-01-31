Draw routes in the root application from within the Api engine. Example:

```ruby
#engines/api/config/routes.rb

Rails.application.routes.draw do
  use_doorkeeper scope: 'api/v1/oauth'
end

Api::Engine.routes.draw do
  scope 'v1' do
    # your other engine routes here
  end
end
```