To override the controllers used by the stall routing, you can use the `stall.rb` initializer `config.controllers` config.

```ruby
config.controllers = { products: 'products' }
```

Please see the initializer file in your app, or in [the source code](https://github.com/rails-stall/stall/blob/master/lib/generators/stall/install/templates/initializer.rb) to know more about how it works.

