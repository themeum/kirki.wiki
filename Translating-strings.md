![Kirki Toolkit Documentation](https://cloud.githubusercontent.com/assets/588688/10711934/9fe82206-7a93-11e5-8c6b-60e23a031c68.png)

Kirki as a plugin is already translation-ready.

However, in case you embed the plugin in a theme you may want to change the wording of some strings, or even change the textdomain to your own.

To do that you can use the `kirki/config` filter:

```php
/**
 * If you need to include Kirki in your theme,
 * then you may want to consider adding the translations here
 * using your textdomain.
 * 
 * If you're using Kirki as a plugin this is not needed.
 */
function kirki_demo_configuration_sample_i18n( $config ) {

    $strings = array(
        'background-color' => __( 'Background Color', 'kirki' ),
        'background-image' => __( 'Background Image', 'kirki' ),
        'no-repeat' => __( 'No Repeat', 'kirki' ),
        'repeat-all' => __( 'Repeat All', 'kirki' ),
        'repeat-x' => __( 'Repeat Horizontally', 'kirki' ),
        'repeat-y' => __( 'Repeat Vertically', 'kirki' ),
        'inherit' => __( 'Inherit', 'kirki' ),
        'background-repeat' => __( 'Background Repeat', 'kirki' ),
        'cover' => __( 'Cover', 'kirki' ),
        'contain' => __( 'Contain', 'kirki' ),
        'background-size' => __( 'Background Size', 'kirki' ),
        'fixed' => __( 'Fixed', 'kirki' ),
        'scroll' => __( 'Scroll', 'kirki' ),
        'background-attachment' => __( 'Background Attachment', 'kirki' ),
        'left-top' => __( 'Left Top', 'kirki' ),
        'left-center' => __( 'Left Center', 'kirki' ),
        'left-bottom' => __( 'Left Bottom', 'kirki' ),
        'right-top' => __( 'Right Top', 'kirki' ),
        'right-center' => __( 'Right Center', 'kirki' ),
        'right-bottom' => __( 'Right Bottom', 'kirki' ),
        'center-top' => __( 'Center Top', 'kirki' ),
        'center-center' => __( 'Center Center', 'kirki' ),
        'center-bottom' => __( 'Center Bottom', 'kirki' ),
        'background-position' => __( 'Background Position', 'kirki' ),
        'background-opacity' => __( 'Background Opacity', 'kirki' ),
        'ON' => __( 'ON', 'kirki' ),
        'OFF' => __( 'OFF', 'kirki' ),
        'all' => __( 'All', 'kirki' ),
        'cyrillic' => __( 'Cyrillic', 'kirki' ),
        'cyrillic-ext' => __( 'Cyrillic Extended', 'kirki' ),
        'devanagari' => __( 'Devanagari', 'kirki' ),
        'greek' => __( 'Greek', 'kirki' ),
        'greek-ext' => __( 'Greek Extended', 'kirki' ),
        'khmer' => __( 'Khmer', 'kirki' ),
        'latin' => __( 'Latin', 'kirki' ),
        'latin-ext' => __( 'Latin Extended', 'kirki' ),
        'vietnamese' => __( 'Vietnamese', 'kirki' ),
        'serif' => _x( 'Serif', 'font style', 'kirki' ),
        'sans-serif' => _x( 'Sans Serif', 'font style', 'kirki' ),
        'monospace' => _x( 'Monospace', 'font style', 'kirki' ),
    );

    $config['i18n'] = $strings;

    return $config;

}
add_filter( 'kirki/config', 'kirki_demo_configuration_sample_i18n' );
```