## 1. Add the plugin as a TGMPA dependency

This will prompt the user to install the plugin, within WordPress admin, using http://tgmpluginactivation.com/

### A. Config approach

Example from [./wpdtrt-gallery.php](https://github.com/dotherightthing/wpdtrt-gallery/blob/9c0dec0edcb3adbc741a2809dab2fd6ddab92ac6/wpdtrt-gallery.php#L184-L194)

```
    $wpdtrt_gallery_plugin = new WPDTRT_Gallery_Plugin(
      array(
        ...
        'plugin_dependencies' => array(
          // Dependency: Gallery viewer is initialised as sections are scrolled into view
          array(
            'name'          => 'DTRT Content Sections',
            'slug'          => 'wpdtrt-contentsections',
            'source'        => 'https://github.com/dotherightthing/wpdtrt-contentsections/releases/download/0.0.1/release.zip',
            'version'       => '0.0.1',
            'external_url'  => 'https://github.com/dotherightthing/wpdtrt-contentsections',
            'required'      => true,
          ),
          ...
        )
      )
    );
```

### B. Class approach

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

Example from [.//src/class-wpdtrt-gallery-plugin.php](https://github.com/dotherightthing/wpdtrt-gallery/blob/9c0dec0edcb3adbc741a2809dab2fd6ddab92ac6/src/class-wpdtrt-gallery-plugin.php#L50-L65)

```
    protected function wp_setup() {

        parent::set_plugin_dependency(
            array(
                'name'      => 'DTRT EXIF',
                'slug'      => 'wpdtrt-exif',
                'required'  => true
            ),
            array(
                'name'      => 'Regenerate Thumbnails',
                'slug'      => 'regenerate-thumbnails',
                'required'  => false
            )
        );

    	parent::wp_setup();
```

## 2. Make the plugin available locally

Adding the plugin as a Composer dependency makes it available in a semi or fully automated testing environment.

Example from [./composer.json](https://github.com/dotherightthing/wpdtrt-tourdates/blob/eccf36b93f2342a04dca6a227ea0f303033bc728/composer.json#L19-L22)

```
    "require": {
        "dotherightthing/wpdtrt-plugin": "^1.0.0",
        "ambrosite/nextprevious-post-link-plus": "2.4.*"
    },
```

As the plugin is intended to be installed via WordPress rather than Composer, it is likely not listed on Packagist.org. If the plugin is listed on the [WordPress Plugin Repository](https://wordpress.org/plugins/) the source code will be stored in SVN, rather than a Git-based VCS such as e.g. Github. Make Composer aware of the source by adding a custom package in Private Packagist, or to the `repositories` section of `composer.json`.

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