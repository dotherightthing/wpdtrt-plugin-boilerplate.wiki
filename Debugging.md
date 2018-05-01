## DTRT Debug

PHP can be debugged using the bundled [DTRT Debug](https://github.com/dotherightthing/wpdtrt-debug).

## Setup

Add this code to `your_wordpress_folder/wp-config.php`:

```
define('WP_DEBUG', true);

if ( WP_DEBUG ) {
  define('WP_DEBUG_LOG', true);
  define('WP_DEBUG_DISPLAY', false);
  @ini_set('display_errors', 0);
}
```

## Usage

```
<?php
...
global $debug;
$debug->log( $STRING_OR_ARRAY );
...

?>
```

[Other debugging functions are available](https://github.com/dotherightthing/wpdtrt-debug#filephp).

## Viewing debug messages

Debug messages are output to `your_wordpress_folder/wp-content/debug.log`