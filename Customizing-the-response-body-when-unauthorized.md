By default, doorkeeper returns a simple header-only response of 401:Unauthorized when the token is invalid. The code for this behavior is located [here](https://github.com/applicake/doorkeeper/blob/master/lib/doorkeeper/helpers/filter.rb).

A message can be added to the response body in this case by defining a method in your controller, like so:

```ruby
class ApplicationController < ActiveController::Base
  def doorkeeper_unauthorized_render_options(error:)
    {:json => {:error => "Not authorized"}}
  end
end
```
