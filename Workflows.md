## Summary

The DTRT WordPress Plugin Boilerplate system uses Yeoman, Gulp and Travis build systems. Common workflows are outlined below.

### Status

* Stable @ 1.6.1
* TODO: explain the functionality of the NPM scripts (see [#177](https://github.com/dotherightthing/wpdtrt-plugin-boilerplate/issues/177))

### On this page

1. [System requirements](#system-requirements)
2. [Create a new plugin](#create-a-new-plugin)
3. [Prepare boilerplate or plugin for development](#prepare-boilerplate-or-plugin-for-development)
4. [Add new features to the boilerplate](#add-new-features-to-the-boilerplate)
5. [Test changes](#test-changes)
6. [Release an update](#release-an-update)

***

## Usage

### System requirements

1. [WordPress](https://wordpress.org/)
2. [Node.js & NPM](https://nodejs.org/en/)
3. [Composer](https://getcomposer.org/)
4. [Yarn](https://yarnpkg.com/en/)
5. [Gulp](https://gulpjs.com/)

### Create a new plugin

1. [Install and run the DTRT WordPress Plugin Boilerplate Generator](https://github.com/dotherightthing/generator-wp-plugin-boilerplate#installation) (Yeoman).

### Prepare boilerplate or plugin for development

1. Install (any new) PHP dependencies (Composer)
2. Install PHP and front-end dependencies which don't have `composer.json` files (Yarn)
3. Lint SCSS, PHP and JavaScript code
4. Generate PHP and JavaScript documentation
5. Compile SCSS into CSS
6. Transpile ES6 JS into ES5

```
$ yarn run build
```

### Add new features to the boilerplate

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

This complexity is hidden from plugin releases, which need only reference the release versions:

> Release 0.1.8
> * Update wpdtrt-plugin-boilerplate to 1.4.38
> * Sync with generator-wpdtrt-plugin-boilerplate 0.7.25

Note: While Travis CI can also verify compatibility between the plugin and boilerplate, it is most efficient to run these tests in the local development environment first. This reduces commit noise and provides a clearer upgrade path for existing generated plugins.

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

Note: The above process is recommended as an alternative to updating `composer.json` to target `dev-master`. Generated plugins target specific versions of the boilerplate for clarity, and may require other generated plugins for unit testing. Therefore it would be difficult to change all dependencies to use the `dev-master` version, and attempting to `composer update` to this version would likely fail.

### Test changes

Lint code and run unit tests:

```
$ yarn run test
```

If this fails, the test environment may be missing or out of date. Reinstall it first:

```
$ yarn run install_deps
$ yarn run test
```

### Release an update

#### Boilerplate

1. Test changes, on local dev
1. Commit tested changes
1. Update canonical boilerplate version in `package.json`
   ```
   # Disable automatic tag creation when yarn version is run
   npm config set version-git-tag false

   # Change node version
   n 11.15.0

   # Do versioning
   npm run version
   ```
1. This automatically runs the script of the same name, to trigger [DTRT WordPress Plugin Bump](https://github.com/dotherightthing/gulp-wpdtrt-plugin-bump)
   ```
   # Change node version
   n 11.15.0

   # runs automatically
   npm run version
   ```
1. Update `readme.txt`:
   ```
   * Fixed issue foo with bar (#123)
   * Added unicorns (#456)
   ```
1. Commit with similar message
1. Push.
1. If tests pass, and log is clear, tag and push again.
1. Update Github Release notes

#### Generated plugin

1. Test changes, on local dev
1. Commit tested changes
1. Update the boilerplate version in `composer.json`
1. Download the latest packages and update the autoload file:
   ```
   composer update
   ```
1. Update canonical plugin version in `package.json`
   ```
   // Disable automatic tag creation when yarn version is run
   yarn config set version-git-tag false

   // Do versioning
   ```
1. This automatically runs the script of the same name, to trigger [DTRT WordPress Plugin Bump](https://github.com/dotherightthing/gulp-wpdtrt-plugin-bump)
   ```
   // runs automatically
   yarn run version
   ```
1. Update `readme.txt`:
   ```
   * Update wpdtrt-plugin-boilerplate from n.n.n to n.n.n
   * Sync with generator-wpdtrt-plugin-boilerplate (n.n.n to n.n.n)
   * Other plugin-specific changes..
   ```
1. Commit with similar message
1. Push.
1. If tests pass, and log is clear, tag and push again.
1. Update Github Release notes