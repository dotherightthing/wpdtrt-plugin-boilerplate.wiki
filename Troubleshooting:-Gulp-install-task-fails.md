## `gulp install` fails

```
gulp install --gulpfile ./vendor/dotherightthing/wpdtrt-plugin/gulpfile.js --cwd ./  
```

### Error message

If you have debugging enabled, a message similar to this will be output to `debug.log`:

> Call to undefined function did_action() in /Volumes/DanBackup/Websites/wpdtrt-blocks/vendor/tgmpa/tgm-plugin-activation/class-tgm-plugin-activation.php

### Explanation

[TGMPA](https://github.com/TGMPA/TGM-Plugin-Activation/) is a 3rd party module for requiring and loading (PHP-based) plugins into WordPress. TGMPA allows developers to tell theme/plugin users that they could/should/must have a particular plugin, and notifies them when an update is available. It mirrors the functionality of the built-in WordPress plugin management system, but also crucially allows developers to require plugins which haven't been published to the [WordPress Plugin Directory](https://wordpress.org/plugins/) (including the DTRT plugins), although the update notifications don't work in that case.

DTRT WP Plugin uses TGMPA to specify plugin dependencies when building WordPress themes, and when building plugins that piggyback on existing plugin functionality. DTRT WP Plugin also loads these plugins via Composer, so that unit tests can be run with them present, but they are not bundled with the plugin as it breaks their upgrade path via WordPress.

TGMPA has a known issue with its autoloading. The code within the autoloaded files appears to assume that it will be run within a WordPress environment. This doesn't happen until the PHPUnit step of the build, so TGMPA fails, taking out PHPDoc in the process. See [TGMPA: Fatal error when using composer](https://github.com/TGMPA/TGM-Plugin-Activation/issues/236) and [DTRT WP Plugin: PHPDoc fails due to TGMPA](https://github.com/dotherightthing/wpdtrt-plugin/issues/12)

DTRT WP Plugin sidesteps this issue by deferring the loading of TGMPA until after PHPDoc has run. In order to prevent TGMPA from being loaded too soon, a reference to the TGMPA package is stored within a (valid) custom key in composer.json's `extra` field - `require-after-phpdoc`. 

https://github.com/dotherightthing/wpdtrt-plugin/blob/0136da826f7350726cd11d4403d426eae6aadfa7/composer.json#L48-L52