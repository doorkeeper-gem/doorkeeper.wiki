Clone or fork the project on Github. Make sure you have [[bundler | http://gembundler.com/]] installed and install dependencies with:

``` console
rails=3.2.8 orm=active_record bundle install
```

You should be able to run all specs:

``` console
rails=3.2.8 orm=active_record bundle exec rake
```

There is also local engine server if you need to test views/flows:

```console
rails=3.2.8 orm=active_record bundle exec rails server
```

### Guidelines

- Send pull requests **with** topic branches.
- Don't forget to add your change to the Changelog.
- No tests, no merge. If you are in trouble finding a way to test, feel free to ask for help on the Pull Request.
- Doorkeeper supports various ORMs and Rails/Ruby versions. One simple way to run full integration is by using [[travis-ci | http://travis-ci.org/]]. Since Github integrates with Travis, your pull request must be green :-)
