## 1. Add the plugin as a TGMPA dependency

This will prompt the user to install the plugin, within WordPress admin, using http://tgmpluginactivation.com/

Example from [./src/class-wpdtrt-tourdates-plugin](https://github.com/dotherightthing/wpdtrt-tourdates/blob/7dcbeef5eba3ed06c8e2b3114eb23979dd946aaa/src/class-wpdtrt-tourdates-plugin.php#L52-L62)

```
    protected function wp_setup() {

		parent::set_plugin_dependency(
			array(
				'name'      => 'Ambrosite Next/Previous Post Link Plus',
				'slug'      => 'ambrosite-nextprevious-post-link-plus',
				'required'  => true
			)
		);

    	parent::wp_setup();
```

## 2. Make the plugin available locally

Adding the plugin as a Composer dependency makes it available locally for PHPUnit tests.

Example from [./composer.json](https://github.com/dotherightthing/wpdtrt-tourdates/blob/eccf36b93f2342a04dca6a227ea0f303033bc728/composer.json#L19-L22)

```
    "require": {
        "dotherightthing/wpdtrt-plugin": "^1.0.0",
        "ambrosite/nextprevious-post-link-plus": "2.4.*"
    },
```

As the plugin is intended to be installed via WordPress rather than Composer, it is likely not listed on Packagist.org. Make Composer aware of the source by adding a custom package in Private Packagist, or to the `repositories` section of `composer.json`.

Example from the `wpdtrt-tourdates` mirror on [packagist.com](https://packagist.com/orgs/dotherightthing/packages/139748/)

```
{
    "type": "package",
    "package": {
        "name": "ambrosite/nextprevious-post-link-plus",
        "version": "2.4.0",
        "source": {
            "type": "svn",
            "url": "https://plugins.svn.wordpress.org/ambrosite-nextprevious-post-link-plus/",
            "reference": "trunk/"
        }
    }
}
```

## 3. Load the plugin during automated unit tests

Example from [./tests/bootstrap.php](https://github.com/dotherightthing/wpdtrt-tourdates/blob/7dcbeef5eba3ed06c8e2b3114eb23979dd946aaa/tests/bootstrap.php#L21-L28)

```
/**
 * Manually load the plugin being tested, and any dependencies.
 */
function _manually_load_plugin() {
	require dirname( dirname( __FILE__ ) ) . '/wpdtrt-tourdates.php';
	require dirname( dirname( __FILE__ ) ) . '/vendor/ambrosite/nextprevious-post-link-plus/ambrosite-post-link-plus.php';
}
tests_add_filter( 'muplugins_loaded', '_manually_load_plugin' );
```

## 4. Document the dependency

Example from [./tests/test-wpdtrt-tourdates.php](https://github.com/dotherightthing/wpdtrt-tourdates/blob/7dcbeef5eba3ed06c8e2b3114eb23979dd946aaa/tests/test-wpdtrt-tourdates.php#L548-L552)

```
	/**
	 * Test tourdiaries post type navigation
	 * 	Note: ambrosite-nextprevious-post-link-plus is loaded in bootstrap.php
	 */
	public function test_post_navigation() {
```

Example from [./README.md](https://github.com/dotherightthing/wpdtrt-tourdates/blob/master/README.md)

```
## Dependencies

1. The bicycle navigation is built on top of [Ambrosite Next/Previous Post Link Plus](https://wordpress.org/plugins/ambrosite-nextprevious-post-link-plus/)
```