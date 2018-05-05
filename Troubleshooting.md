## Summary

Common issues and solutions.

### Status

* Added @ 1.3.6
* Needs further documentation re `[reference needed]`

***

## Plugin won't activate

> PHP Fatal error:  require_once(): Failed opening required '/path/to/pluginname/vendor/tgmpa/tgm-plugin-activation/class-tgm-plugin-activation.php' (include_path='.:/Applications/MAMP/bin/php/php5.6.30/lib/php') in /path/to/pluginname/vendor/dotherightthing/wpdtrt-plugin/src/Plugin.php on line 161

This error indicates that the TGMPA plugin loader dependency is missing. Certain workflows [reference needed] remove TGMPA to prevent conflicts with the documentation generators.

### Fix:

Run the following workflow:

```
gulp dev --gulpfile ./vendor/dotherightthing/wpdtrt-plugin/gulpfile.js --cwd ./
```