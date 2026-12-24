# SleepingKingStudios::Tools

A library of utility services and concerns to expand the functionality of core classes without polluting the global namespace.

<blockquote>
  Read The
  <a href="https://www.sleepingkingstudios.com/sleeping_king_studios-tools" target="_blank">
    Documentation
  </a>
</blockquote>

## About

SleepingKingStudios::Tools is tested against MRI Ruby 3.2 through 4.0.

### Documentation

Documentation is generated using [YARD](https://yardoc.org/), and can be generated locally using the `yard` gem.

### License

SleepingKingStudios::Tools is released under the [MIT License](https://opensource.org/licenses/MIT).

### Contribute

The canonical repository for this gem is on [GitHub](https://github.com/sleepingkingstudios/sleeping_king_studios-tasks). Community contributions are welcome - please feel free to fork or submit issues, bug reports or pull requests.

### Code of Conduct

Please note that the `SleepingKingStudios::Tools` project is released with a [Contributor Code of Conduct](https://github.com/sleepingkingstudios/sleeping_king_studios-tools/blob/master/CODE_OF_CONDUCT.md). By contributing to this project, you agree to abide by its terms.

## Getting Started

Add the gem to your `Gemfile` or `gemspec`:

```ruby
gem 'sleeping_king_studios-tools'
```

Require `SleepingKingStudios::Tools` in your code:

```ruby
require 'sleeping_king_studios/tools'
```

To ensure that <a href="https://www.sleepingkingstudios.com/sleeping_king_studios-tools/tools/messages" target="_blank">message definitions</a> are loaded, call the `SleepingKingStudios::Tools` initializer in the entry point to your application. This can be a `bin` script, a `config/application.rb` file, a `spec_helper.rb`, and so on.

```ruby
SleepingKingStudios::Tools.initializer.call
```

Alternatively, if you are writing shared code that requires `SleepingKingStudios::Tools`, or that itself needs to load content *exactly once* but not *when the library is loaded*, you can <a href="https://www.sleepingkingstudios.com/sleeping_king_studios-tools/initializer" target="_blank">define an initializer</a> for your own library. For example, for a library that defines shared code around space and the planets:

```ruby
module Space
  @initializer = SleepingKingStudios::Tools::Toolbox::Initializer.new do
    SleepingKingStudios::Tools.initializer.call

    # Initializers can safely call other initializers to ensure
    # dependencies are set up.
    Physics.initializer.call

    Space.load_configuration
  end

  def self.initializer = @initializer
end
```

You can then initialize your library and all of its dependencies with a single call to `Space.initializer.call`.
