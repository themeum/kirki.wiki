![Kirki Toolkit Documentation](https://cloud.githubusercontent.com/assets/588688/10711934/9fe82206-7a93-11e5-8c6b-60e23a031c68.png)

![Color-Alpha Field](https://raw.githubusercontent.com/aristath/kirki-docs/e7a608753b4ff52c3d6ee4b3851f55e6c2c8ddd1/images/fields/color-alpha.gif)

```php
Kirki::add_field( '', array(
    'type'        => 'color-alpha',
    'settings'     => 'color_alpha_demo',
    'label'       => __( 'This is the label', 'kirki' ),
    'description' => __( 'This is the control description', 'kirki' ),
    'help'        => __( 'This is some extra help text.', 'kirki' ),
    'section'     => 'my_section',
    'default'     => 'rgba(0,0,0,.7)',
    'priority'    => 10,
) );
```

* If your default value is an rgba value, then you can use either the `color` or the `color-alpha` values as the field `type`.
* If your default value is a hex value, then you will have to specify `color-alpha` as the field's `type`.

> Please keep in mind that you should always use WordPress's i18n functions for your labels and descriptions so they are translatable. More information on WordPress's i18n functions can be found on the [WordPress Codex](https://codex.wordpress.org/I18n_for_WordPress_Developers).

## Known issues:

This field **requires** that another, normal color control exists in your customizer. If not, then it will not work as it requires some objects loaded when the default color is loaded.