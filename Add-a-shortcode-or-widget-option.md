## Register an option

The option array describes an input field which will be used to set a value on the plugin options page in WordPress admin.

Input field types are self-documented in [./views/form-element-*.php](https://github.com/dotherightthing/wpdtrt-plugin/tree/master/views].

Example from [./wpdtrt-map.php](https://github.com/dotherightthing/wpdtrt-map/blob/master/wpdtrt-map.php)

```
    $instance_options = array(
      'unique_id' => array(
        'type' => 'number',
        'size' => 3,
        'label' => __('Unique ID', 'wpdtrt-map'),
      ),
      'enlargement_link_text' => array(
        'type' => 'text',
        'size' => 30,
        'label' => __('Enlargement link text', 'wpdtrt-map'),
        'tip' => __('e.g. View larger map', 'wpdtrt-map')
      )
    );
```