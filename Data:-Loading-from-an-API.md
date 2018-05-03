## Summary

DTRT WP Plugin supports Ajax API requests.

### Status

* Unstable @ 1.3.2
* Needs further testing & documentation

***

## Usage

### Request data from API

To implement an API request to your own plugin, add a `get_api_data` method.

Example from [DTRT Blocks](https://github.com/dotherightthing/wpdtrt-blocks):

```
    public function get_api_data() {
        $plugin_options = $this->get_plugin_options();
        $datatype = $plugin_options['datatype']['value']; // value must be set in options array
        $endpoint = 'http://jsonplaceholder.typicode.com/' . $datatype;
        $args = array(
            'timeout' => 30, // seconds to wait for the request to complete
            'blocking' => true // false = nothing loads
        );
        $response = wp_remote_get(
            $endpoint,
            $args
        );
        /**
         * Return the body, not the header
         * Note: There is an optional boolean argument, which returns an associative array if TRUE
         */
        $data = json_decode( $response['body'] );
        // Save the data and retrieval time
        $this->set_plugin_data( $data );
        $this->set_plugin_data_options( array(
            'last_updated' => time()
        ) );
        return $data;
    }
```

### Triggering a call to the API

API data is loaded via Ajax when the plugin settings are saved (assuming that an API key has been supplied in the provided form field).

### Get saved data

```
$data = $this->get_plugin_data();
```