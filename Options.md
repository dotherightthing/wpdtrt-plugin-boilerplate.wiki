Various options are stored in a single, multidimensional `$options` array, which is stored in the WordPress Options table.

## `$options['plugin_options']`

* What: Global options available anywhere in the Plugin
* Format: An array of options, each describing a form input for data display and collection
* Defaults: Set in [wpdrt-pluginname.php](https://github.com/dotherightthing/wpdtrt-plugin/blob/master/wpdtrt-plugin.php)
* Updates: Updated via user input on plugin options page
* See: [Options: Add a global option](https://github.com/dotherightthing/wpdtrt-plugin/wiki/Options:-Add-a-global-option)

## `$options['plugin_dependencies']`

* What: WordPress plugin dependencies required by the Plugin
* Format: An array of [TGMPA dependencies](http://tgmpluginactivation.com/configuration/), each describing a source repository
* Defaults: Set in [wpdrt-pluginname.php](https://github.com/dotherightthing/wpdtrt-plugin/blob/master/wpdtrt-plugin.php) (config object)
* Updates: Set in [class-wpdtrt-pluginname-plugin](https://github.com/dotherightthing/wpdtrt-plugin/blob/master/src/class-wpdtrt-test-plugin.php) (`set_plugin_dependency()` in `wp_setup()`)
* See: [Options: Add a WordPress plugin dependency](https://github.com/dotherightthing/wpdtrt-plugin/wiki/Options:-Add-a-WordPress-plugin-dependency)

## `$options['instance_options']`

* What: Widget & Shortcode options
* Format: An array of options, each describing a form input for data display and collection
* Defaults: Set in [wpdrt-pluginname.php](https://github.com/dotherightthing/wpdtrt-plugin/blob/master/wpdtrt-plugin.php)
* Updates: Updated via user input on widget screen, and coded shortcode options
* See: [Options: Add a shortcode or widget option](https://github.com/dotherightthing/wpdtrt-plugin/wiki/Options:-Add-a-shortcode-or-widget-option)

## `$options['plugin_data']`

* What: API response
* Format: JSON
* Defaults: Set in [class-wpdtrt-pluginname-plugin](https://github.com/dotherightthing/wpdtrt-plugin/blob/master/src/class-wpdtrt-test-plugin.php) (`get_api_data()`)
* Updates: Updated via repeat calls to the API after a timeout (via options page)
* See: -

## `$options['plugin_data_options']`

* What: meta data attached to the plugin data, to determine refresh frequency
* Format: An array containing two options: `last_updated` and `force_refresh`
* Defaults: -
* Updates: TODO - Via options page?
* See: -