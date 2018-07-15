## Summary

DTRT WordPress Plugin Boilerplate supports user-configurable plugin dependencies.

### Status

* Stable @ 1.4.39
* Needs further documentation and testing re adding 3rd party styles and scripts.
* PHPUnit has a conflict when loading plugins with autoloaders (as MU plugins)

***

## Usage

Example from `./composer.json`:

```
    "require-dev": {
        ...
        "dotherightthing/wpdtrt-contentsections": "^0.1.7",
        "wpackagist-plugin/ambrosite-nextprevious-post-link-plus": "2.4.*"
    },
    "extras": {
        "require-wp": [
            {
                "name": "DTRT Content Sections",
                "host": "github",
                "repository": "dotherightthing/wpdtrt-contentsections",
                "file": "wpdtrt-contentsections.php",
                "description": "The gallery viewer is initialised as these are scrolled into view"
            },
            {
                "name": "Ambrosite Next/Previous Post Link Plus",
                "host": "wpackagist",
                "repository": "wpackagist-plugin/ambrosite-nextprevious-post-link-plus",
                "file": "ambrosite-post-link-plus.php",
                "description": "Provides the base for the bicycle navigation"
            }
        ]
    },
```

### `require-dev`

Adding the plugin as a Composer dev dependency makes it available in a semi or fully automated unit testing environment.

### `require-wp`

Adding the plugin as a WordPress dependency registers it with TGMPA ([TGM Plugin Activation](http://tgmpluginactivation.com/)). This enables a notification and install/update flow in WP Admin.

This information is also used to load files for unit testing.

The additional description describes why the dependency is necessary.