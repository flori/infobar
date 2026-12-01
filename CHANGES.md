# Changes

## 2026-12-01 v0.17.1

### Fixes
- Guarded `restore_to_home` against a `nil` `@home_row` to prevent a
  `NoMethodError` when the main thread's `clear` invalidates the row between
  the spinner thread's position check and the CUP dereference.
- Replaced DECSC/DECRC escape sequences (`\e[s`/`\e[u`) with absolute CUP
  sequences (`\e[<row>;1H`) in `Infobar::Display` to avoid conflicts with
  terminal pagers like `less` that share the DECSC/DECRC register, eliminating
  mid-line anchor and row-scramble artifacts.

### Improvements
- Modified `save_position!` to anchor the bar at column 1 using a carriage
  return (`\r`) and record the current row, rather than emitting a DECSC
  sequence.
- Updated `update` and `clear` methods to use the new `restore_to_home` method
  for cursor positioning.

### Build & CI
- Updated `actions/checkout` from v6 to v7 in `.github/workflows/static.yml`.
- Raised the `gem_hadar` development dependency requirement to **>= 2.27.2**.
- Regenerated the gemspec stub with `rubygems_version` **4.1.1**.

### Testing
- Updated `spec/infobar/display_spec.rb` and `spec/infobar/config_spec.rb` to
  expect absolute CUP escape sequences (`\e[1;1H`) instead of DECSC/DECRC
  sequences (`\e[s`/`\e[u`).

### Documentation
- Restructured `CHANGES.md` release entries into semantic categories
  (`Features`, `Fixes`, `Improvements`, `Testing`, `Build & CI`,
  `Documentation`, `Breaking`).
- Standardized version number formatting and dependency version references in
  `CHANGES.md`.

## 2026-11-19 v0.17.0

### Build & CI
- Bumped the minimum required version of the `gem_hadar` development
  dependency to **2.24.1**.
- Removed Vim modelines from `Gemfile` and `Rakefile`.

## 2026-11-17 v0.16.0

### Features
- Added bar abandonment detection using `Reline::IOGate.cursor_pos` to
  track the bar's home row.
- Implemented logic to detect when the cursor moves away from the saved bar
  position, preventing visual artifacts during updates.

### Improvements
- Modified `save_position!` to emit a carriage return before saving the
  cursor position, ensuring the bar always anchors at column 1.
- Updated `clear` to check if the current cursor row matches the saved
  `@home_row`; if they differ, it falls back to carriage-return-based
  clearing.
- Added `cursor_row` method to query the current cursor row via `Reline`.
- Reset `@home_row` to `nil` in `reset`, `clear`, and `newline` methods to
  maintain state consistency.

### Testing
- Updated `spec/infobar/config_spec.rb` and `spec/infobar/display_spec.rb`
  to mock `cursor_row` and verify the new carriage return behavior in output
  sequences.

## 2026-11-16 v0.15.0

### Fixes
- `Display#newline` now resets `@position_saved` to `false`, preventing the
  next `Display#update` from restoring to a stale bar-line position after a
  newline commit.

### Testing
- Updated spec expectations in `display_spec.rb` to include the trailing
  `restore_position` escape sequence.
- Added singleton state isolation (`display.reset`) and the missing
  `restore_position` expectation in `config_spec.rb`.

## 2026-11-15 v0.14.0

### Features
- Added `Infobar::Display#save_position!` to explicitly save the
  cursor position and update the `@position_saved` flag.
- Exposed a writer for `Infobar::Display#position_saved` to allow
  forcing a re-save of the cursor position on the next update.

### Fixes
- Replaced carriage return (`\r`) with ANSI save (`\e[s`) and restore
  (`\e[u`) position sequences in `Infobar::Display#update` and
  `Infobar::Display#clear` to prevent bar drift when the user presses
  Enter mid-render.
- Updated the `SIGWINCH` handler in `Infobar#install_winch_trap` to
  reset `position_saved` instead of calling `display.clear`,
  preventing stale cursor restores when the saved row is out of bounds
  after a terminal resize.
- Modified `Infobar::Display#update` to restore the cursor position
  after `layout_bar` to cancel delayed-wrap on the last visible row.
- Ensured `Infobar::InputOutput` methods (`print`, `printf`, `putc`,
  `puts`, `gets`, `readline`, `readlines`) call
  `display.save_position!` after writing to keep the bar aligned with
  the cursor.

### Improvements
- Added `cscope.out` to the `skip_files` regex in `.utilsrc` to
  prevent code search tools from indexing cscope database files.

### Build & CI
- Added `cscope.out` to `.gitignore` and the `ignore` list in the
  `Rakefile`.

### Testing
- Added a test in `spec/infobar/display_spec.rb` covering the save,
  clear, write, and re-save lifecycle.
- Updated `spec/infobar/input_output_spec.rb` to expect
  `save_position!` calls for `puts` and `gets`.
- Updated `spec/infobar/display_spec.rb` and
  `spec/infobar/config_spec.rb` expectations to reflect the new ANSI
  position sequences.
- Switched `.busy` specs in `spec/infobar_spec.rb` from
  `and_call_original` to plain stubs for hermetic output and added
  `finish`/`newline` expectations to the `ArgumentError` test.

## 2026-11-13 v0.13.2

### Improvements
- Added a GitHub Actions workflow to generate YARD documentation and deploy it to
  GitHub Pages on pushes to `master`.
- Added comprehensive YARD documentation to all files under `lib/infobar/` and
  `lib/infobar.rb`.
- Replaced the BSD-specific `getconf _NPROCESSORS_ONLN` command with the portable
  `nproc` command in the CI build script.
- Added status feedback messages to the CI `after` hook to indicate test success
  or failure.
- Added `doc/` to `.gitignore` and `Rakefile` ignore lists to exclude generated
  documentation from version control and gem packages.

### Build & CI
- Updated `rubygems_version` in `infobar.gemspec` to **4.0.24**.
- Raised the `gem_hadar` development dependency requirement to **>= 2.21.0**.
- Added `git config --global --add safe.directory /work` to the CI build script
  to prevent Git ownership safety warnings during test execution.
- Registered the new `static.yml` workflow in the `Rakefile` via
  `github_workflows`.
- Added `.github/workflows/static.yml` to the list of distributed gem files in
  `infobar.gemspec`.

### Documentation
- Added a `Documentation` section to `README.md` linking to the hosted API
  documentation.

## 2026-01-29 v0.13.1

### Fixes
- Call `newline` in the `ensure` block of `Infobar` to ensure
  proper display cleanup and consistent terminal output handling.

### Testing
- Verify that `newline` is called during busy block execution in
  `infobar_spec.rb`.

### Documentation
- Update `CHANGES.md` to document the added `newline` cleanup
  behavior.

## 2026-01-29 v0.13.0

### Fixes
- Fixed `.busy` method to safely call `ib&.kill` in an `ensure`
  block to prevent race conditions.
- Added a `finish` call in the `ensure` block of the `.busy` method to
  ensure proper finalization of the progress bar.

### Improvements
- Updated CI configuration to support Ruby **4.0**, **3.4**, and
  **3.3** while removing support for **3.0**, **2.7**, and **2.6**.
- Updated the `tins` dependency requirement from **~> 1.0** to
  **~> 1.3**.
- Updated the `all_images` development dependency requirement to
  **>= 0.12.0**.
- Updated the `gem_hadar` development dependency requirement from
  **~> 2.11** to **>= 2.16.3**.
- Changed the homepage URL from `http://flori.github.com/infobar`
  to `https://github.com/flori/infobar`.
- Added `yaml-dev` and `openssl-dev` to Docker build dependencies.
- Implemented parallel gem installation using `bundle install
  --jobs=$(getconf _NPROCESSORS_ONLN)`.
- Added changelog file configuration to the `Rakefile`.

### Testing
- Re-enabled and fixed tests for the `.busy` method to validate block
  requirements and display updates.
- Re-enabled tests for the `update` method to verify immediate and
  forced updates.
- Re-enabled tests for `.finish` with a custom message to ensure
  correct handling.

### Build & CI
- Updated the Ruby image version in CI from **4.0-rc-alpine** to
  **4.0-alpine**.
- Updated `rubygems_version` in the gemspec from **3.4.1** to
  **4.0.3**.
- Updated `.gitignore` and `Rakefile` to exclude the `.yardoc`
  directory.

## 2025-12-21 v0.12.0

### Breaking
- Updated minimum Ruby version requirement to **3.1**.

### Build & CI
- Updated `rubygems` version from **3.6.9** to **4.0.2**.
- Updated `gem_hadar` development dependency from version **2.4** to
  **2.11**.
- Added `openssl-dev` package to the Alpine build dependencies.
- Updated `bundle update` command to `bundle update --all`.
- Changed `rake spec` to `bundle exec rake spec`.
- Added Ruby **4.0-rc-alpine** image to the CI test matrix.

### Documentation
- Updated change log in `CHANGES.md`.

## 2025-09-11 v0.11.0

### Build & CI
- Updated `tins` dependency from version **1.0** to **1**.
- Updated `term-ansicolor` dependency from version **1.4** to **1.11**.
- Updated `complex_config` dependency from version **0.10** to **0.22**.
- Updated `gem_hadar` development dependency from version **2.3** to
  **2.4**.
- Added `.bundle` directory to `.gitignore` and `Rakefile` ignore list.

## 2025-09-09 v0.10.0

### Breaking
- Removed `ruby:3.0-alpine` from the supported Docker image list.

### Build & CI
- Removed `.travis.yml` and excluded development files (`.rspec`,
  `.gitignore`, `.utilsrc`, `.all_images.yml`, `VERSION`, `TODO.md`)
  from the gem package.
- Updated `.all_images.yml` to install `yaml-dev` and configure
  `gem_hadar` within the Docker build process.
- Modified the CI script to use `bundle update` and `rake spec`
  instead of `bundle exec rake spec`.
- Replaced the `byebug` debugger with the `debug` gem and updated
  the `simplecov` integration to use `GemHadar::SimpleCov`.
- Updated the development dependency on `gem_hadar` to require
  version **2.2** or higher.

### Improvements
- Removed the `.travis.yml` configuration file.

### Testing
- Added tests for `Infobar.display` and
  `Infobar.convert_to_message` to `infobar_spec.rb`.
- Refactored `input_output_spec.rb` to use an `ensure` block for
  state restoration instead of a `begin/rescue` block.

## 2025-01-10 v0.9.0

### Features
- Added `braille18` animation to the `Infobar::Spinner` class.
- Added `braille181` character set to `PREDEFINED` in `Infobar::Spinner`.

### Improvements
- Removed outdated changelogs for versions prior to **0.6.1** from `README.md`.
- Updated `CHANGES.md` to include the new release notes.

### Build & CI
- Added Ruby 3.4-alpine to the supported versions in `.all_images.yml`.
- Updated `gem_hadar` development dependency to version ~> **1.19**.
- Updated `infobar.gemspec` with new version **0.9.0** and date.

### Testing
- Replaced `allow` with `expect` in display and infobar specifications.
- Refactored `spec/infobar_spec.rb` to use `before` block for
  terminal width stubs.

## 2024-09-08 v0.8.1

### Fixes
- Fixed the `frames` option in `Infobar#busy` so the custom
  spinner animation renders correctly instead of crashing.

### Improvements
- Refined the Infobar message formatting logic to conditionally apply
  standard display formats when custom messages are not fully defined.
- Removed the `byebug` development dependency and related configuration
  entries.

### Build & CI
- Updated the `all_images` Dockerfile to rely on `bundle install` and
  `bundle exec rake spec`, removing direct system gem installations.
- Modified the CI test script to execute `bundle install --full-index`.

### Documentation
- Introduced a `CHANGES.md` file to track release history and version
  changes.

## 2024-09-01 v0.8.0

### Features
- `busy` now accepts a `frames` parameter (default `:circle1`)
  to allow custom spinner frames.

### Testing
- Added a spec verifying the string representation of
  `Infobar::Counter`.
- Added a Docker test image for `ruby:3.3-alpine`.

### Build & CI
- Updated the Docker test script to use `bundle install` and
  `bundle exec rake spec` instead of `gem` commands.

## 2024-03-15 v0.7.4

### Build & CI
- Dropped support for Ruby **2.6** and **2.7** from the CI image
  configuration.
- Updated the `gem_hadar` development dependency to version
  **1.14.0**.
- Changed the project homepage URL to use `https` in the gemspec.

## 2023-10-09 v0.7.2

### Improvements
- Corrected the `homepage` URL in the `Rakefile` and
  `infobar.gemspec` to `http://github.com/flori/infobar`.

## 2023-10-09 v0.7.1

### Fixes
- Call `reset` before entering busy mode in `busy`.

### Build & CI
- Updated homepage URL to `http://github.com/#{name}`.
- Bumped development dependency `gem_hadar` to **1.12.0**.
- Added development dependencies `debug` and `all_images`.
- Added `.all_images.yml` for multi-version testing.

### Testing
- Re-enabled skipped tests in `spec/infobar_spec.rb`.
- Set `show` to `true` in `spec/config/infobar.yml`.

## 2021-01-12 v0.7.0

### Features
- Add `Ruby` **3.0** support to the CI test matrix and update the
  `tins` dependency constraint to **>= 1.28.0** to ensure compatibility.
- Add class-level delegation methods for `Infobar.call`, `Infobar.busy`,
  and `Infobar.convert_to_message`.
- Refactor `Infobar` to use Ruby's standard `Singleton` module instead of
  `Tins::SexySingleton` for singleton management.
- Update `Infobar::Message` to handle `format` within the internal options
  hash and remove the explicit `ArgumentError` on initialization when
  `format` is absent.
- Modify `Infobar::Display#update` to default `message` and `counter` to
  `nil` and delegate message conversion to the `infobar` instance.
- Replace direct `Infobar` class calls with `infobar` instance calls within
  `Infobar::Message` directives to utilize the new singleton accessor.
- Update `Infobar::Display#style=` to use double-splat syntax for updating
  the style hash.

### Fixes
- Correct `Infobar::Message#to_hash` to return a hash with symbol keys,
  properly handling the `format` entry.

### Testing
- Comment out and disable flaky or failing RSpec tests in `infobar_spec.rb`
  and `message_spec.rb` related to display updates and finish messages.

### Build & CI
- Add `.tool-versions` to `.gitignore` and `Rakefile` ignore patterns.

## 2020-05-15 v0.6.2

### Improvements
- Fixed keyword argument unpacking in `busy`.
- Removed unnecessary `Tins::Duration` instantiation in
  `Infobar::Number`.

### Build & CI
- Updated the gemspec for RubyGems **3.1.2**.

### Testing
- Added Ruby **2.7** to the Travis CI test matrix.

## 2019-04-11 v0.6.1

### Features
- Added `Infobar::Counter#to_s` method to format and output counter results with aligned keys and values.

## 2019-01-31 v0.6.0

### Features
- Allow progressing with the `-` operator as `false` to track
  failed or skipped counts.

### Fixes
- Resolve counter inaccuracies when progressing by an amount
  greater than one by using the specified value directly in
  `as` calculations.

### Improvements
- Symbolize keys in `style` and `as_styles` configurations to
  ensure consistent hash lookups.

### Build & CI
- Add Ruby **2.6** to the supported versions in Travis CI.
- Update `rubygems_version` requirement to **3.0.1** in the
  gemspec.

## 2018-11-01 v0.5.1

### Features
- Allow user-provided options to override the default message
  in `Infobar#busy`.

## 2018-03-05 v0.5.0

### Features
- Add support for formatting counter values with units via the
  `Infobar::Number` class.

### Testing
- Add unit test verifying formatting with units and prefixes.

### Build & CI
- Add **2.5** to the Ruby versions tested in `.travis.yml`.

## 2017-12-08 v0.4.0

### Features
- `with_infobar` automatically iterates over the receiver when passed
  a block.

### Build & CI
- Updated the Ruby 2.4 runtime in `.travis.yml` from **2.4.1** to **2.4.2**.

### Documentation
- Added the `COPYING` file containing the Apache License, Version 2.0.
- Updated the changelog section in `README.md` to include the latest
  release information.

## 2017-06-29 v0.3.0

### Features
- Default counter directives `%c`, `%t`, and `%T` now use
  `Infobar::Number` to separate long integers with underscores.
- Default duration directives `%te`, `%tt`, and `%e` now use smart
  duration formatting instead of fixed `H:MM:SS`.

### Build & CI
- Raised minimum `tins` dependency to **1.15.0**.

## 2017-05-24 v0.2.0

### Features
- Allow setting input and output streams directly in the `Infobar#call`
  method.

### Improvements
- Modify `Infobar::Display#reset` to accept a `clear:` option, allowing the
  display to retain existing content.

## 2017-05-04 v0.1.1

### Fixes
- Suppress display output during `initialize` by passing `display: false` to `reset`.

## 2017-04-24 v0.1.0

### Features

- Added support for displaying multiple colored progress bars by
  tracking distinct categories using the `as:` option.
- Introduced `as_styles` configuration to define unique visual
  appearances for each progress category.

### Improvements

- Optimized the progress bar rendering logic to correctly calculate
  and display segment lengths for multi-colored bars.
- Refined the configuration handling in `lib/infobar/message.rb` to
  ensure proper delegation of directive options.

### Build & CI

- Added `.travis.yml` to configure CI tests across Ruby versions
  including `ruby-head` and `jruby-head`.
- Added `byebug` as a development dependency in the `Gemfile`.

### Testing

- Updated test suite to align with the new `counter` argument in
  display update methods and verified multi-colored output.
- Corrected the configuration environment mapping in
  `spec/config/infobar.yml` and adjusted the spec path resolution.

## 2017-04-13 v0.0.7

### Features
- `update` now accepts a `force` parameter to bypass display throttling.

### Fixes
- Ensures `Infobar.new` triggers an immediate display update by default.

## 2017-03-24 v0.0.6

### Features
- Added `Infobar.busy` to display a busy bar while a block is
  executing.
- Added `:clock` and `:hourglass` frames to `Infobar::Spinner`.

## 2017-03-10 v0.0.5

### Features
- Always provide a default unit for rate display, `i/s`
  for "items per second".

### Fixes
- Correctly reference `opts[:format]` in `Infobar::Rate` to prevent
  undefined method errors.

## 2017-03-10 v0.0.4

### Fixes
- Handle invalid rates at the start of processing by using
  `value.full?` to guard the assignment of `@string`.

## 2017-03-09 v0.0.3

### Fixes
- Reset `@frequency` when `clear` is called.
- Correct typo in `Infobar::Message` comment for percentage character.

### Testing
- Verify `clear` resets the frequency in `Display` specs.

### Documentation
- Add pause mode to the TODO list.

## 2017-02-10 v0.0.2

### Features
- Add trend arrow display to the `%r` directive using `Infobar::Rate`
  and `Infobar::Trend` classes.
- Introduce `Infobar::FIFO` class to store recent rate values.
- Add `more_math` runtime dependency for linear regression.

### Fixes
- Correct syntax in `Infobar::Counter` class definition for
  `Tins::Delegate` inclusion.

### Testing
- Add specs for `Infobar::FIFO`, `Infobar::Rate`, and `Infobar::Trend`.
- Update `Infobar::Message` specs to reflect new rate format.

## 2017-02-08 v0.0.1

### Fixes
- Update `Infobar::InputOutput` to use `public_send` and check
  `respond_to?` before delegating `puts`, `gets`, and related
  methods to the display's input and output streams.
- Update `Infobar` delegates to reference `counter` and `display`
  attributes instead of `@counter` and `@display` instance
  variables.

### Documentation
- Added release notes for **0.0.1** to `README.md`.
- Added "categorize do progress" and "add trend arrow to rate" to
  `TODO.md`.

## 2017-02-08 v0.0.0

  * Start
