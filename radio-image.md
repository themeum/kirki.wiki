![Kirki Toolkit Documentation](https://cloud.githubusercontent.com/assets/588688/10711934/9fe82206-7a93-11e5-8c6b-60e23a031c68.png)

![Radio-Image Field](https://raw.githubusercontent.com/aristath/kirki-docs/e7a608753b4ff52c3d6ee4b3851f55e6c2c8ddd1/images/fields/radio-image.gif)

```php
Kirki::add_field( '', array(
    'type'        => 'radio-image',
    'settings'     => 'radio_image_demo',
    'label'       => __( 'This is the label', 'kirki' ),
    'description' => __( 'This is the control description', 'kirki' ),
    'help'        => __( 'This is some extra help text.', 'kirki' ),
    'section'     => 'my_section',
    'default'     => '',
    'priority'    => 10,
    'choices'     => array(
        'option-1' => admin_url() . '/images/align-left-2x.png',
        'option-2' => admin_url() . '/images/align-center-2x.png',
        'option-3' => admin_url() . '/images/align-right-2x.png',
    ),
) );
```

The `choices` argument is an array containing the keys of the options and the URLs to your images. It is defined essentially exactly like a normal [[radio]] field the only difference is that instead of a label for each option we use a URL.

> Please keep in mind that you should always use WordPress's i18n functions for your labels and descriptions so they are translatable. More information on WordPress's i18n functions can be found on the [WordPress Codex](https://codex.wordpress.org/I18n_for_WordPress_Developers).