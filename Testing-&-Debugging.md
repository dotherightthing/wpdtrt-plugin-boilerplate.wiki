## Summary

DTRT WordPress Plugin Boilerplate supports common & best practice approaches to debugging and testing.

### Status

* Stable @ 1.5.0
* Needs further documentation and testing re Tenon Accessibility testing via WordPress

***

## Usage

### Testing

#### A) Demo shortcode

The [demo shortcode](https://github.com/dotherightthing/wpdtrt-plugin-boilerplate/wiki/Settings-page:-Add-a-demo-shortcode) can also be useful in checking that different shortcode arguments and combinations generate the correct output.

***

#### B) Manual testing

Testing the plugin in a dedicated WordPress install prevents other plugins from contributing their own bugs.

***

#### C) WordPress Unit tests

Unit tests may be authored in `./tests/test-pluginname.php`.

##### Authoring WordPress Unit tests

Useful links:

* [DTRT - PHP Unit Testing, revisited](https://gist.github.com/dotherightthing/c8dede3241909e931e62deaf3acf7b8b)
* https://phpunit.readthedocs.io/en/7.1/configuration.html
* http://richardsweeney.com/testing-integrations/
* [Collection of notes on WP_UnitTestCase](https://gist.github.com/benlk/d1ac0240ec7c44abd393)
* https://core.trac.wordpress.org/browser/trunk/tests/phpunit/includes/factory.php
* https://core.trac.wordpress.org/browser/trunk/tests/phpunit/includes/factory/
* [How to Use WP_UnitTestCase go_to() to Simulate Current Page](https://stackoverflow.com/questions/35442512/how-to-use-wp-unittestcase-go-to-to-simulate-current-pageclass-wp-unittest-factory-for-term.php)
* https://codesymphony.co/writing-wordpress-plugin-unit-tests/#object-factories
* https://miya0001.github.io/wp-unit-docs/
* https://codesymphony.co/creating-your-own-wordpress-unit-test-factories/
* [What's the difference between a mock & stub?](https://stackoverflow.com/a/27151309)

##### Automated WordPress testing (local)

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
yarn run build

// Run tests
yarn run test
```

*If you are having problems installing the WordPress Test Suite, please read [PHP Unit Testing, revisited](http://kb.dotherightthing.dan/php/wordpress/php-unit-testing-revisited/) for setup gotchas and solutions.*

##### Automated WordPress testing (CI server)

When code is pushed to the GitHub repository, any WordPress unit tests are automatically run by the Travis CI (Continious Integration) server.

If any of these tests fail, the `build|passing` badge on the GitHub project page will change to read `build|failing`. Click the badge to view the Travis build log to better understand which test has failed.


##### Tenon Accessibility testing via WordPress

TODO: Code needs to be merged into boilerplate and documented here.

* [DTRT WordPress Plugin Boilerplate - Add Tenon WCAG linting (#121)](https://github.com/dotherightthing/wpdtrt-plugin-boilerplate/issues/121)
* [DTRT Gallery 1.7.15 - Shortcode test](https://github.com/dotherightthing/wpdtrt-gallery/blob/master/tests/test-wpdtrt-gallery.php)

### WordPress Debugging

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

***

#### D) Cypress.io Front End Unit tests

Note: Requires DTRT WordPress Plugin Boilerplate 1.5.7+

##### Configuration

Configuration is handled by the [DTRT WordPress Plugin Boilerplate Generator](https://github.com/dotherightthing/generator-wpdtrt-plugin-boilerplate), but you may also edit this as follows:

###### Base URL

* Edit cypress.json
  ```
  "baseUrl": "https://dontbelievethehype.co.nz",
  ```

Note: Live website URLs are preferable (see [#92](https://github.com/dotherightthing/generator-wpdtrt-plugin-boilerplate/issues/92)).

###### Tenon

* Get a new API key: <https://tenon.io/register.php>
* Get an existing API key: <https://tenon.io/apikey.php>
* Add the key to your local environment: <https://github.com/dotherightthing/generator-wpdtrt-plugin-boilerplate/wiki/Set-up-environmental-variables>

##### Usage

```
yarn cypress:open
```

##### Code samples

* https://github.com/dotherightthing/automated-testing-cypress
* https://docs.cypress.io/

***

### Documentation

* JavaScript (JSDoc, see `jsdoc.json`)
* PHP (PHP Documentor, see `phpdoc.dist.xml`)