#Classes and Objects

##Classes

A class is a definition to create an object. They contain member variables and member functions. A class acts as a "recipe", for the object, pre-defining what it will consist of.

Ex:
```ruby
require 'redcarpet'
markdown = Redcarpet.new("Hello World!")
puts markdown.to_html
```

##Objects

An object is an instance of a class. A class does not exist in memory until it is instantiated somewhere in the code. When the object is instantiated, the recipe is being "cooked" based on the recipe (class definition).
