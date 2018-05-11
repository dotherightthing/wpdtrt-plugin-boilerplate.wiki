## Status

* Added @ 1.3.6
* Updated @ 1.4.15
* Revisit [TODO CHECK]

## Trigger

1. `gulp bump --gulpfile ./vendor/dotherightthing/wpdtrt-plugin/gulpfile.js --cwd ./  `
2. Commit
3. Push to Github
4. Travis runs

## Error message

If you have debugging enabled, a message similar to this will be output to `debug.log`:

> [01:28:09] ========== phpunit ==========
> [01:28:09]  
> Installing...
> Running as single site... To run multisite, use -c tests/phpunit/multisite.xml
> PHP Fatal error:  Class 'DoTheRightThing\WPPlugin\r_1_4_14\Plugin' not found in /home/travis/build/dotherightthing/wpdtrt-gallery/vendor/dotherightthing/wpdtrt-contentsections/src/class-wpdtrt-contentsections-plugin.php on line 19
> Fatal error: Class 'DoTheRightThing\WPPlugin\r_1_4_14\Plugin' not found in /home/travis/build/dotherightthing/wpdtrt-gallery/vendor/dotherightthing/wpdtrt-contentsections/src/class-wpdtrt-contentsections-plugin.php on line 19
> [01:28:10] 'phpunit' errored after 887 ms

## Explanation

### Background

Some generated plugins have other generated plugins as dependencies.

For example:

* `wpdtrt-anchorlinks` depends on `wpdtrt-contentsections`
* `wpdtrt-gallery` depends on `wpdtrt-contentsections`
* `wpdtrt-weather` depends on `wpdtrt-exif`

For each plugin, `tests/bootstrap.php` is responsible for loading the plugin into the test WordPress environment. In order to test that the plugins are compatible, and dependencies are also loaded here.

### Cause

[TODO - check]

When the unit tests run, the plugin and its dependencies are loaded.

In a normal WordPress environment, each plugin would be loaded separately (DTRT WP Plugin uses TGMPA to manage this). Each dependency would bundle its own copy of DTRT WP Plugin, and so could use whichever version it required.

In the WordPress test environment, each plugin is also loaded separately (via `test/bootstrap.php`), but the automated composer install only installs the DTRT WP Plugin dependency of the *dependee* (`wpdtrt-anchorlinks` or `wpdtrt-gallery`) [TODO CHECK].

When plugins are loaded, the first one to use a version of `wpdtrt-plugin` will be the one that decides what is autoloaded [TODO CHECK]. 

Therefore if `wpdtrt-contentsections` is not updated __before__ `wpdtrt-anchorlinks`, an update of `wpdtrt-anchorlinks` will lock in the outdated dependency information associated with `wpdtrt-contentsections`.

## Solution

When bulk updating plugins, update `wpdtrt-contentsections` and `wpdtrt-exif` first

## Alternative Solution

1. Check that [Private Packagist](https://packagist.com/) has the most recent copy.
