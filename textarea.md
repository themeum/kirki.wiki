![Kirki Toolkit Documentation](https://cloud.githubusercontent.com/assets/588688/10711934/9fe82206-7a93-11e5-8c6b-60e23a031c68.png)

![Textarea Field](https://raw.githubusercontent.com/aristath/kirki-docs/e7a608753b4ff52c3d6ee4b3851f55e6c2c8ddd1/images/fields/textarea.gif)

```php
Kirki::add_field( '', array(
    'type'        => 'textarea',
    'settings'     => 'textarea_demo',
    'label'       => __( 'This is the label', 'kirki' ),
    'description' => __( 'This is the control description', 'kirki' ),
    'help'        => __( 'This is some extra help text.', 'kirki' ),
    'section'     => 'my_section',
    'default'     => __( 'This is some default text', 'kirki' ),
    'priority'    => 10,
) );
```

The default value for text controls can be any string you want.

> Please keep in mind that you should always use WordPress's i18n functions for your labels and descriptions so they are translatable. More information on WordPress's i18n functions can be found on the [WordPress Codex](https://codex.wordpress.org/I18n_for_WordPress_Developers).