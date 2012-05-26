## From 0.3.x to 0.4.x

### Database changes:

The column `resource_owner_id` accepts null values, since we now support Client Credentials flow.

```ruby
change_column :oauth_access_tokens, :resource_owner_id, :integer, :null => true
```

### API changes:

#### Scopes

Two things were changed in scopes

- The configuration for scopes has changed. You now have to use `default_scopes` and `optional_scopes` instead of the `authorization_scopes` block:

```ruby
Doorkeeper.configure do
  default_scopes  :public
  optional_scopes :write, :update
end
```

- You have to translate your scopes into a your application's locale file.

```yaml
en:
  doorkeeper:
    scopes:
      public: "Access your public data"
      write:  "Update your data"
```

## From 0.2.x to 0.3.x

### Database changes:

Add indexes to database:

```ruby 
class UpgradeToVersion03 < ActiveRecord::Migration
  def change
    add_index :oauth_applications, :uid, :unique => true
    add_index :oauth_access_grants, :token, :unique => true
    add_index :oauth_access_tokens, :token, :unique => true
    add_index :oauth_access_tokens, :resource_owner_id
    add_index :oauth_access_tokens, :refresh_token, :unique => true
  end
end
```

## From 0.1.x to 0.2.x

### API changes:

- `doorkeeper_for` does not accept `:all` option anymore
- `doorkeeper_for` only accepts `:except` option when `:all` was specified

### Database changes:

```ruby
class UpgradeToVersion02 < ActiveRecord::Migration
  def change
    add_column :oauth_access_grants, :scopes, :string

    # If you are upgrading from version 0.1.0, uncomment the line below
    # add_column :oauth_access_grants, :revoked_at, :datetime

    add_column    :oauth_access_tokens, :refresh_token, :string
    add_column    :oauth_access_tokens, :scopes,        :string
    add_column    :oauth_access_tokens, :expires_in,    :integer
    remove_column :oauth_access_tokens, :expires_at
  end
end
```