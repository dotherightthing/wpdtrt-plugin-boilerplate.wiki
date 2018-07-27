## Summary

DTRT WordPress Plugin Boilerplate handles loading of plugin Stylesheet files.

### Status

* Stable @ 1.5.3
* Needs further documentation re loading of additional stylesheets

***

## Usage

### Default stylesheets

* `frontend.css` stylesheet is automatically added to public facing pages
* `backend.css` stylesheet is automatically added to admin pages

These stylesheets are editable at:

* `./scss/frontend.scss` (plugin)
* `./scss/backend.scss` (plugin)

To regenerate the compiled `.css` versions:

```
// setup (if not run already)
composer install
yarn install 

// compile and watch for changes
yarn run watch
```
