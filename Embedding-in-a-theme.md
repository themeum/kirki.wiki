![Kirki Toolkit Documentation](https://cloud.githubusercontent.com/assets/588688/10711934/9fe82206-7a93-11e5-8c6b-60e23a031c68.png)

The recommended method for using Kirki is to install it as a plugin.

However in some cases we understand that you may need to instead include it as a library in your theme/plugin.

In order to properly do that, please follow the instructions below:

* Copy the plugin folder in your theme (for example in *{theme_folder}/kirki*).
* Include the main plugin file in your theme's functions.php file:

	`include_once( dirname( __FILE__ ) . '/kirki/kirki.php' );`
* Add a filter to change the URL that will be used for the plugin's assets. This can be done using the `kirki/config` filter:

```php
/**
 * Change the URL that will be used by Kirki
 * to load its assets in the customizer.
 */
function kirki_update_url( $config ) {

    $config['url_path'] = get_stylesheet_directory_uri() . '/kirki/';
    return $config;

}
add_filter( 'kirki/config', 'kirki_update_url' );
```