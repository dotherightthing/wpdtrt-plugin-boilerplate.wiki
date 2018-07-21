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

##### Local `.sublime-project` settings

```
{
    "SublimeLinter.linters.phpcs.disable": false,
    "SublimeLinter.linters.phpcs.standard": "${folder}/phpcs.xml",
    "SublimeLinter.linters.phpcs.args": ["-s", "--warning-severity=0"]
}
```

##### Global project settings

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

#### Disable specific sniffs

This is useful during development.

In `./phpcs.xml`:

```
<?xml version="1.0"?>
<ruleset name="DTRT">
    <description>WordPress and Squizz standards with DTRT dev exclusions</description>
    <!--   -->
    <rule ref="Squiz">
        <severity>0</severity>
        <exclude name="Generic.Strings.UnnecessaryStringConcat"/>
        <exclude name="Generic.WhiteSpace.DisallowTabIndent.TabsUsed"/>
        <exclude name="Generic.Arrays.DisallowLongArraySyntax.Found"/>
        <exclude name="PEAR"/>
    </rule>
    <rule ref="WordPress">
        <severity>0</severity>
        <exclude name="WordPress.Files.FileName"/>
        <exclude name="WordPress.CSRF.NonceVerification"/>
        <exclude name="WordPress.XSS.EscapeOutput"/>
        <exclude name="WordPress.VIP.ValidatedSanitizedInput"/>
    </rule>
</ruleset>
```

### Automated running of lints

```
yarn run lint
```

This is also run during the Travis CI build.