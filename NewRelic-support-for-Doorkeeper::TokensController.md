# NewRelic suport

By default, `/oauth/token` requests do not appear in NewRelic.

In order to enable them, add bellow to `lib/doorkeeper/newrelic.rb`

```ruby
Doorkeeper::TokensController.class_eval do
  include ::NewRelic::Agent::Instrumentation::ControllerInstrumentation
  add_transaction_tracer :create
end
```

Append this line to `config/initializers/doorkeeper.rb`
```ruby 
require_relative '../../lib/doorkeeper/newrelic'
```

After server restart, requests to `/oauth/token` will appear in NewRelic.