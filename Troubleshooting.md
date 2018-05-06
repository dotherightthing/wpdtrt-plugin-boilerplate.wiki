## Summary

Common issues and solutions.

### Status

* Added @ 1.3.6
* Needs further documentation: `[reference needed]`

***

## Old version of DTRT WP Plugin is loaded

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

### Fix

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