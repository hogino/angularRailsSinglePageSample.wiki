Grape
=====

install grape
-------------

```ruby
# Gemfile
gem 'grape'
```

setting api directory load
--------------------------

```ruby
config.paths.add File.join('app', 'api'), glob: File.join('**', '*.rb')
config.autoload_paths += Dir[Rails.root.join('app', 'api', '*')]
```

setting routes
--------------

```ruby
mount ['create class']::API => '/'
```

