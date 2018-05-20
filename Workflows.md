## Summary

DTRT WP Plugin uses Gulp and Travis build systems and provides several different workflows.

### Status

* Stable @ 1.3.2
* Needs further documentation, see [#60](https://github.com/dotherightthing/generator-wp-plugin-boilerplate/issues/60)
* Builds are long running and require optimisation, see [#60](https://github.com/dotherightthing/generator-wp-plugin-boilerplate/issues/60)

***

## Usage

### System requirements

1. [WordPress](https://wordpress.org/)
2. [Node.js & NPM](https://nodejs.org/en/)
3. [Composer](https://getcomposer.org/)
4. [Yarn](https://yarnpkg.com/en/)
5. [Gulp](https://gulpjs.com/)

### Development

#### Set up a new plugin

1. [Install and run the WordPress Plugin Boilerplate Generator](https://github.com/dotherightthing/generator-wp-plugin-boilerplate#installation).

#### Run development build task

1. Install (any new) PHP dependencies (Composer)
2. Install PHP and front-end dependencies which don't have `composer.json` files (Yarn)
3. Lint PHP and JavaScript code
4. Generate PHP and JavaScript documentation
5. Convert SCSS into CSS, and watch for future changes
```
// from a generated 'child' plugin:
$ gulp dev --gulpfile ./vendor/dotherightthing/wpdtrt-plugin/gulpfile.js --cwd ./

// from this plugin
$ gulp dev
```

#### Run unit tests

WP_UnitTestCase tests create a dedicated WordPress environment at runtime.

```
// Make mysqladmin available to install-wp-tests.sh
// https://github.com/dotherightthing/wpdtrt-plugin/issues/68
$ source ~/.bash_profile

// Install WordPress Test Suite
$ bash bin/install-wp-tests.sh YOUR_TESTING_DB_NAME YOUR_TESTING_DB_USERNAME YOUR_TESTING_DB_PASSWORD 127.0.0.1 latest

// Run ./tests
$ phpunit
```

*If you are having problems installing the WordPress Test Suite, please read [PHP Unit Testing, revisited](http://kb.dotherightthing.dan/php/wordpress/php-unit-testing-revisited/) for setup gotchas and solutions.*

### Add new features to DTRT Plugin

1. Commit code and push to `wpdtrt-plugin`
2. To test integration in a child plugin:
3. Locate `composer.json`:
```
"dotherightthing/wpdtrt-plugin": "^1.0.0",
```
4. Change to:
```
"dotherightthing/wpdtrt-plugin": "dev-master",
```
5. Download the update: 
```
composer update
```

### Bump version

__Requires: DTRT WP Plugin 1.4.5+__

The root `package.json` is the canonical source for the current `version` of DTRT WP Plugin and its child plugins.

1. manually update `version` field in the root copy of `package.json`
2. automatically perform text replacements to reflect the new version:

```
// 2a. from DTRT WP Plugin
$ gulp bump

// 2b. or, from a generated 'child' plugin, which has DTRT WP Plugin as a dependency
$ gulp bump --gulpfile ./vendor/dotherightthing/wpdtrt-plugin/gulpfile.js --cwd ./
```

### Distribution

#### Run distribution build task

1. Install (any new) PHP dependencies (Composer)
2. Install PHP and front-end dependencies which don't have `composer.json` files (Yarn)
3. Lint PHP and JavaScript code
4. Generate PHP and JavaScript documentation
5. Convert SCSS into CSS
6. Generate `./release.zip`

```
// from a generated 'child' plugin:
$ gulp dist --gulpfile ./vendor/dotherightthing/wpdtrt-plugin/gulpfile.js --cwd ./

// from this plugin
$ gulp dist
```
