## 1. Register a new plugin option

The option array describes an input field which will be used to set a value on the plugin options page in WordPress admin.

Example from [./wpdtrt-exif.php](https://github.com/dotherightthing/wpdtrt-exif/blob/master/wpdtrt-exif.php)

```
    $plugin_options = array(
      'google_static_maps_api_key' => array(
        'type' => 'text',
        'label' => __('Google Static Maps API Key', 'wpdtrt-exif'),
        'size' => 50,
        'tip' => __('https://developers.google.com/maps/documentation/static-maps/ > GET A KEY', 'wpdtrt-exif')
      )
    );
```