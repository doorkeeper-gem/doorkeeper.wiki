You can skip the doorkeeper_for filter with `:if` or `:unless` blocks.

```ruby
# make html version of your API public
doorkeeper_for :all, :if => lambda { request.format.html? }
```
or with ruby v2 and above

```ruby
# make html version of your API public
doorkeeper_for :all, :if => { request.format.html? }
```
or with unless

```ruby
# require the token only for Ajax requests
doorkeeper_for :all, :unless => lambda { request.format.xhr? }
```

or with ruby v2 or above

```ruby
# require the token only for Ajax requests
doorkeeper_for :all, :unless => { request.format.xhr? }
```