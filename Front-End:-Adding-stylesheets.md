## Default stylesheets

* `frontend.css` stylesheet is automatically added to public facing pages
* `backend.css` stylesheet is automatically added to admin pages

These stylesheets are editable via `./scss/frontend.scss` and `./scss/backend.scss`

To regenerate `./css/frontend.css` and `./css/backend.css`

```
gulp css --gulpfile ./vendor/dotherightthing/wpdtrt-plugin/gulpfile.js --cwd ./
```
