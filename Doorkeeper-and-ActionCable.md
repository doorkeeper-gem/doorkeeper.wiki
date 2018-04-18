Doorkeeper + ActionCable integration (get current user from Doorkeeper OAuth2 Access Token in websocket / ActionCable).

You need to store access token somewhere on a frontend app (local storage or any else strategy) and then send it with WS requests:

```ruby
module ApplicationCable
  class Connection < ActionCable::Connection::Base
    identified_by :current_user

    def connect
      self.current_user = authenticate!
    end

    protected

    def authenticate!
      user = User.find_by(id: access_token.try(:resource_owner_id))

      user || reject_unauthorized_connection
    end

    def access_token
      @access_token ||= Doorkeeper::AccessToken.by_token(
        request.query_parameters[:access_token]
      )
    end
  end
end

# ...

class SomeChannel < ApplicationCable::Channel
  def subscribed
     reject unless current_user
     stream_from 'some'
  end
end
```

Then you need to provide an access token with the requests from your client applications.