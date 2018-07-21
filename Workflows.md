## Summary

The DTRT WordPress Plugin Boilerplate system uses Yeoman, Gulp and Travis build systems. Common workflows are outlined below.

### Status

* Stable @ 1.5.0

***

## Usage

### System requirements

1. [WordPress](https://wordpress.org/)
2. [Node.js & NPM](https://nodejs.org/en/)
3. [Composer](https://getcomposer.org/)
4. [Yarn](https://yarnpkg.com/en/)
5. [Gulp](https://gulpjs.com/)

### Set up a new plugin

1. [Install and run the DTRT WordPress Plugin Boilerplate Generator](https://github.com/dotherightthing/generator-wp-plugin-boilerplate#installation) (Yeoman).
2. Run build task

### Run build task

1. Install (any new) PHP dependencies (Composer)
2. Install PHP and front-end dependencies which don't have `composer.json` files (Yarn)
3. Lint SCSS, PHP and JavaScript code
4. Generate PHP and JavaScript documentation
5. Compile SCSS into CSS
6. Transpile ES6 JS into ES5

```
$ yarn run build
```

### Add new features to DTRT WordPress Plugin Boilerplate

The boilerplate contains functionality which is accessed by generating and configuring a plugin.

Although each plugin has its own focus, every plugin must use the same structure and conventions in order to be compatible with each version of the boilerplate.

Therefore, when updating the boilerplate, it will usually be necessary to update [the Yeoman plugin generator](https://github.com/dotherightthing/generator-wpdtrt-plugin-boilerplate) as well.

The resulting releases of both provide a detailed list of changes which must be made to each existing generated plugin, before it can access the new features added to the current version of the boilerplate.

> Release 0.7.25
> * Load PHPUnit config from boilerplate (0.7.22)
> * Use WPUnit install script from boilerplate (0.7.22)
> * Refactor JS to generate meaningful JSDoc output (0.7.22)
> * Include repository sources in child plugin (0.7.22)
> * Simplify inclusion of boilerplate dev dependencies (0.7.22)
> * Install WordPress plugin dependencies using WordPress Packagist (0.7.22)
> * Don't suggest other packages during composer install/update (0.7.22)
> * Fix Slack notification (0.7.22)
> * ES6 & JSDoc fixes (0.7.22)
> * Specify at least current version of boilerplate dependency (0.7.23)
> * Increase verbosity of composer install messages (0.7.25)
> * Expose GH_TOKEN to Composer via both Travis and Yeoman (0.7.25)

This complexity is hidden from plugin releases, which need only reference the release version:

> Release 0.1.8
> * Update wpdtrt-plugin-boilerplate to 1.4.38
> * Sync with generator-wpdtrt-plugin-boilerplate 0.7.25

Note: While Travis CI can verify some aspects of compatibility between the plugin and boilerplate, it is most efficient to run these tests in the local development environment first. This reduces commit noise and provides a clearer upgrade path for existing generated plugins.

1. In the generated plugin, replace the boilerplate installed by Composer with a symlink to the local copy:
```
cd vendor/dotherightthing
rm -r wpdtrt-plugin-boilerplate
ln -s /Volumes/DanBackup/Websites/wpdtrt-plugin-boilerplate
```
2. Edit the boilerplate on local dev, commit as appropriate
3. Test the boilerplate by running the NPM scripts from the boilerplate's `package.json`
4. Test plugin code compatibility by running the NPM scripts from the plugin's `package.json`
5. When all tests pass, push to Github
6. When all Travis tests pass, bump the version on local dev, then push to Github again

Note: it's not possible to simply edit composer.json to target `dev-master` (the latest commit) as generated plugins target specific versions of the boilerplate for clarity. An update to `dev-master` will fail if the plugin has dependencies of other generated plugins (for unit testing purposes).

### Test changes

Lint code and run unit tests:

```
$ yarn run test
```

If this fails, the test environment may be missing or out of date, so reinstall it first:

```
$ yarn run install_deps
$ yarn run test
```

### Bump version

__Requires: DTRT WordPress Plugin Boilerplate 1.4.5+__

The root `package.json` is the canonical source for the current `version` of DTRT WordPress Plugin Boilerplate and its child plugins.

1. manually update `version` field in the root copy of `package.json`
2. automatically perform text replacements to reflect the new version:

```
$ yarn run version
```

### Release an update to a generated plugin

1. Commit changes
2. Update version in `package.json`
3. `composer update dotherightthing/wpdtrt-plugin-boilerplate`
4. `composer update dotherightthing/wpdtrt-DEPENDENCY-NAME`
5. Update TGMPA required versions to match those of `wpdtrt-DEPENDENCY-NAME`s
6. `yarn run version`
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