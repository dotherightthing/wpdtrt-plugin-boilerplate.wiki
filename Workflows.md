## Summary

DTRT WordPress Plugin Boilerplate uses Gulp and Travis build systems and provides several different workflows.

### Status

* Stable @ 1.3.2
* TODO - Out of date @ 1.4.25 - workflows now combined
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
$ gulp --gulpfile ./vendor/dotherightthing/wpdtrt-plugin-boilerplate/gulpfile.js --cwd ./

// from this plugin
$ gulp
```

### Add new features to DTRT WordPress Plugin Boilerplate

1. Commit code and push to `wpdtrt-plugin-boilerplate`
2. To test integration in a child plugin:
3. Locate `composer.json`:
```
"dotherightthing/wpdtrt-plugin-boilerplate": "^1.0.0",
```
4. Change to:
```
"dotherightthing/wpdtrt-plugin-boilerplate": "dev-master",
```
5. Download the update: 
```
composer update
```

### Bump version

__Requires: DTRT WordPress Plugin Boilerplate 1.4.5+__

The root `package.json` is the canonical source for the current `version` of DTRT WordPress Plugin Boilerplate and its child plugins.

1. manually update `version` field in the root copy of `package.json`
2. automatically perform text replacements to reflect the new version:

```
// 2a. from DTRT WordPress Plugin Boilerplate
$ gulp version

// 2b. or, from a generated 'child' plugin, which has DTRT WordPress Plugin Boilerplate as a dependency
$ gulp version --gulpfile ./vendor/dotherightthing/wpdtrt-plugin-boilerplate/gulpfile.js --cwd ./
```

### Release an update to a generated plugin

1. Commit changes
2. Update version in `package.json`
3. `composer update dotherightthing/wpdtrt-plugin-boilerplate`
4. `composer update dotherightthing/wpdtrt-DEPENDENCY-NAME`
5. Update TGMPA required versions to match those of `wpdtrt-DEPENDENCY-NAME`s
6. `gulp version --gulpfile ./vendor/dotherightthing/wpdtrt-plugin-boilerplate/gulpfile.js --cwd ./`
7. Update `readme.txt`:
```
* Update wpdtrt-plugin-boilerplate to n.n.n
* Sync with generator-wpdtrt-plugin-boilerplate n.n.n 
* Other changes..
```
8. Commit with message referencing release issue
9. Push.
10. If tests pass, and log is clear, tag and push again.
11. Update Github Release

### Run build task

1. Install (any new) PHP dependencies (Composer)
2. Install PHP and front-end dependencies which don't have `composer.json` files (Yarn)
3. Lint PHP and JavaScript code
4. Generate PHP and JavaScript documentation
5. Convert SCSS into CSS
6. Generate `./release.zip`

```
// from a generated 'child' plugin:
$ gulp --gulpfile ./vendor/dotherightthing/wpdtrt-plugin-boilerplate/gulpfile.js --cwd ./

// from this plugin
$ gulp
```
