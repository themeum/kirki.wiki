![Kirki Toolkit Documentation](https://cloud.githubusercontent.com/assets/588688/10711934/9fe82206-7a93-11e5-8c6b-60e23a031c68.png)

The recommended method for using Kirki is to install it as a plugin.

However in some cases we understand that you may need to instead include it as a library in your theme/plugin.

In order to properly do that, please follow the instructions below:

* Copy the plugin folder in your theme (for example in *{theme_folder}/includes/kirki*).
* Include the main plugin file in your theme's functions.php file:

```php
include_once( dirname( __FILE__ ) . '/includes/kirki/kirki.php' );
```

Kirki will auto-detect that it's embedded in a theme and the URLs & paths will automatically be adjusted.

If for some reason the URLs are not properly detected in your setup, you can add the following code in your theme:
```php
if ( ! function_exists( 'my_theme_kirki_update_url' ) ) {
    function my_theme_kirki_update_url( $config ) {
        $config['url_path'] = get_stylesheet_directory_uri() . '/inc/customizer/';
        return $config;
    }
}
add_filter( 'kirki/config', 'my_theme_kirki_update_url' );
```