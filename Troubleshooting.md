## Summary

Common issues and solutions.

### Status

* Added @ 1.3.6
* Needs further documentation: `[reference needed]`

***

## Tests can't be run

### Error message

Running the tests:

```
gulp phpunit --gulpfile ./vendor/dotherightthing/wpdtrt-plugin/gulpfile.js --cwd ./
```

Generates this error message:

> Fatal error: Uncaught exception 'Exception' with message 'Could not find /var/folders/0y/31dr5mx52c98lmldc_zpw3w00000gn/T/wordpress-tests-lib/includes/functions.php, have you run bin/install-wp-tests.sh ?' in /Volumes/DanBackup/Websites/wpdtrt-gallery/tests/bootstrap.php:15

### Explanation

This error indicates that the test framework has not been installed, and the test database not created.

### Common causes

* You have manually edited `composer.json` prior to a commit, then run `composer update`
* You have restarted your machine or recovered from a partial crash
* You have opened a new Terminal window (`bash_profile` issue)

### Solution

Follow the steps to [Run unit tests](https://github.com/dotherightthing/wpdtrt-plugin/wiki/Workflows#run-unit-tests).

## Old version of DTRT WP Plugin is loaded

### Solution

Check that [Private Packagist](https://packagist.com/) has the most recent copy.

## Plugin won't activate

### Error message

If you have debugging enabled, a message similar to this will be output to `debug.log`:

> PHP Fatal error:  require_once(): Failed opening required '/path/to/pluginname/vendor/tgmpa/tgm-plugin-activation/class-tgm-plugin-activation.php' (include_path='.:/Applications/MAMP/bin/php/php5.6.30/lib/php') in /path/to/pluginname/vendor/dotherightthing/wpdtrt-plugin/src/Plugin.php on line 161

### Explanation

This error indicates that the TGMPA plugin loader dependency is missing.

### Common causes

* Certain workflows [reference needed] remove TGMPA to prevent conflicts with documentation generators
* You have manually edited `composer.json` prior to a commit, then run `composer update`

### Solution

Reinstall the TGMPA dependency by running the following workflow:

```
gulp dist --gulpfile ./vendor/dotherightthing/wpdtrt-plugin/gulpfile.js --cwd ./
```

## Constant already defined

### Error message

If you have debugging enabled, a message similar to this will be output to `debug.log`:

> Constant `WPDTRT_PLUGIN_VERSION` already defined in /path/to/pluginname/vendor/dotherightthing/wpdtrt-plugin/index.php on line 21

### Explanation

Please see [Issue 96](https://github.com/dotherightthing/wpdtrt-plugin/issues/96)