### v2.0.0

There are a few breaking changes with `MockFunction` in this version.
* `self` (example_group) is no longer needed as an argument for `new()`
* `:default_value` is no longer supported in the options hash (use block instead)
* `new()` now takes an optional block that exposes the mock function for setting up default behavior
* Mock functions aren't added to a `before(:each)` block internally anymore, so any before behavior needs to be defined in the specs (see [readme](https://github.com/Accuity/rspec-puppet-utils/blob/master/README.md#mockfunction) for examples)

Hiera data file validation has been added so you can run some basic checks against all of your yaml files directly, without having to go through hiera