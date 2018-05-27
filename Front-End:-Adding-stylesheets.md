## Summary

DTRT WordPress Plugin Boilerplate handles loading of plugin Stylesheet files.

### Status

* Stable @ 1.3.2
* Needs further documentation re loading of additional stylesheets

***

## Usage

### Default stylesheets

* `frontend.css` stylesheet is automatically added to public facing pages
* `backend.css` stylesheet is automatically added to admin pages

These stylesheets are editable via `./scss/frontend.scss` and `./scss/backend.scss`

To regenerate `./css/frontend.css` and `./css/backend.css`

```
// setup (if not run already)
composer install
yarn install 

// compile SCSS to CSS
gulp css --gulpfile ./vendor/dotherightthing/wpdtrt-plugin-boilerplate/gulpfile.js --cwd ./
```
