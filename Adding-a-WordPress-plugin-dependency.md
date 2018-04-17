## Add the plugin as a TGMPA dependency

This will prompt the user to install the plugin, within WordPress admin.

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


