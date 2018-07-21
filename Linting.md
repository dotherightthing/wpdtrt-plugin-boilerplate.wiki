## Summary

DTRT WordPress Plugin Boilerplate supports code linting, both during development, and when running automated tests.

### Status

* Stable @ 1.5.0

***

## Usage

### Linters

* SCSS (SassLint, see `.sass-lint.yml`)
* JavaScript (ESLint, see `.eslintrc`)
* PHP (CodeSniffer, see `gulpfile.js)

### Sublime Text integration

* SublimeLinter
* SublimeLinter-eslint
* SublimeLinter-json
* SublimeLinter-phpcs
* SublimeLinter-contrib-sass-lint

#### Run lints while coding in Sublime Text:

Sublime Text > Preferences > Package Settings > SublimeLinter > Settings

```
// SublimeLinter Settings - User
{
	"linters": {
		"jshint": {
			"disable": false,
			"selector": "*.js, gulpfile.js"
		},
		"phpcs": {
			"disable": false,
			"standard": "${folder}/phpcs.xml",
			"args": [
				"-s",
                                "--warning-severity=0"
			]
		}
	}
}
```

#### See all sniffs run by PHPCS

```
$ vendor/bin/phpcs --standard=phpcs.xml -e
```

Source: [Listing phpcs rules and excluding commenting sniff](https://michalzuber.wordpress.com/2017/08/27/listing-phpcs-rules-and-excluding-commenting-sniff/)

### Automated running of lints

```
yarn run lint
```

This is also run during the Travis CI build.