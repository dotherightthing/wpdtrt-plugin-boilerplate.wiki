## Status

* Added @ 1.3.6
* Updated @ 1.4.15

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

## Cause

Some generated plugins have other generated plugins as dependencies.

For example:

* `wpdtrt-anchorlinks` depends on `wpdtrt-contentsections`
* `wpdtrt-gallery` depends on `wpdtrt-contentsections`
* `wpdtrt-weather` depends on `wpdtrt-exif`

If `wpdtrt-contentsections` is not updated __before__ `wpdtrt-anchorlinks`, an update of `wpdtrt-anchorlinks` will lock in the outdated dependency information associated with `wpdtrt-contentsections`.

## Solution

When bulk updating plugins, update `wpdtrt-contentsections` and `wpdtrt-exif` first

## Alternative Solution

1. Check that [Private Packagist](https://packagist.com/) has the most recent copy.
