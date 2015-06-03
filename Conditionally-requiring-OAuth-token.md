You can skip the doorkeeper_for filter with `:if` or `:unless` blocks.

```ruby
# ruby version < 2
# make html version of your API public
doorkeeper_for :all, :if => lambda { request.format.html? }

# ruby version > 2
# make html version of your API public
doorkeeper_for :all, :if => { request.format.html? }
```
or with unless

```ruby
# ruby version < 2
# require the token only for Ajax requests
doorkeeper_for :all, :unless => lambda { request.format.xhr? }

# ruby version > 2
# require the token only for Ajax requests
doorkeeper_for :all, :unless => { request.format.xhr? }
```