## Summary

DTRT WordPress Plugin Boilerplate supports common & best practice approaches to debugging and testing.

### Status

* Stable @ 1.3.2
* Add information on Linting

***

## Usage

### Testing

#### A) Demo shortcode

The [demo shortcode](https://github.com/dotherightthing/wpdtrt-plugin-boilerplate/wiki/Settings-page:-Add-a-demo-shortcode) can also be useful in checking that different shortcode arguments and combinations generate the correct output.

#### B) Manual testing

Testing the plugin in a dedicated WordPress install prevents other plugins from contributing their own bugs.

#### C) Unit tests

Unit tests may be authored in `./tests/test-pluginname.php`.

##### Authoring unit tests

Useful links:

* http://kb.dotherightthing.dan/php/wordpress/php-unit-testing-revisited/ - Links
* http://richardsweeney.com/testing-integrations/
* https://gist.github.com/benlk/d1ac0240ec7c44abd393 - Collection of notes on WP_UnitTestCase
* https://core.trac.wordpress.org/browser/trunk/tests/phpunit/includes/factory.php
* https://core.trac.wordpress.org/browser/trunk/tests/phpunit/includes/factory/
* https://stackoverflow.com/questions/35442512/how-to-use-wp-unittestcase-go-to-to-simulate-current-pageclass-wp-unittest-factory-for-term.php
* https://codesymphony.co/writing-wordpress-plugin-unit-tests/#object-factories

##### Automated testing (local)

WP_UnitTestCase tests create a dedicated WordPress environment at runtime.

###### Environmental variables (1.4.25)

Add your local MySQL credentials to your bash profile, to avoid storing multiple copies of sensitive information.

```
$ sudo nano ~/.bash_profile
$ export WPUNIT_DB_USER="foo"
$ export WPUNIT_DB_PASS="bar"
$ export WPUNIT_DB_HOST="127.0.0.1"
```
###### Running tests

Tests can be run as follows. Test results are output to the Terminal.

```
// Setup (if not run already)
composer install
yarn install 

// Run ./tests
gulp phpunit --gulpfile ./vendor/dotherightthing/wpdtrt-plugin-boilerplate/gulpfile.js --cwd ./
```

###### Reinstalling the WPUnit test suite (1.4.25)

If tests cannot be run, you may need to set up the test suite again:

```


// Update shell
// to make environmental variables available to bin/install-wp-tests.sh
// (PATH to mysqladmin, WPUNIT_DB_USER, WPUNIT_DB_PASS, WPUNIT_DB_HOST)
// https://github.com/dotherightthing/wpdtrt-plugin-boilerplate/issues/68
$ source ~/.bash_profile

// Install WordPress Test Suite
$ gulp wpunit_install --gulpfile ./vendor/dotherightthing/wpdtrt-plugin-boilerplate/gulpfile.js --cwd ./

// Run ./tests
$ phpunit
```

*If you are still having problems installing the WordPress Test Suite, please read [PHP Unit Testing, revisited](http://kb.dotherightthing.dan/php/wordpress/php-unit-testing-revisited/) for setup gotchas and solutions.*

##### Automated testing (CI server)

When code is pushed to the GitHub repository, any unit tests are automatically run by the Travis CI (Continious Integration) server.

If any of these tests fail, the `build|passing` badge on the GitHub project page will change to read `build|failing`. Click the badge to view the Travis build log to better understand which test has failed.

### Debugging

#### A) Debug helper

PHP can be debugged using the bundled [DTRT Debug](https://github.com/dotherightthing/wpdtrt-debug).

##### Setup

Add this code to `your_wordpress_folder/wp-config.php`:

```
define('WP_DEBUG', true);

if ( WP_DEBUG ) {
  define('WP_DEBUG_LOG', true);
  define('WP_DEBUG_DISPLAY', false);
  @ini_set('display_errors', 0);
}
```

##### Usage

```
<?php
...
global $debug;
$debug->log( $STRING_OR_ARRAY );
...

?>
```

[Other debugging functions are available](https://github.com/dotherightthing/wpdtrt-debug#filephp).

##### Viewing debug messages

Debug messages are output to `your_wordpress_folder/wp-content/debug.log`

### Linting

TODO (PHPDoc, Gulp, JSLint, PHPCS etc)