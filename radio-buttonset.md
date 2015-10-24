![Kirki Toolkit Documentation](https://cloud.githubusercontent.com/assets/588688/10711934/9fe82206-7a93-11e5-8c6b-60e23a031c68.png)

![Radio-Buttonset Field](https://raw.githubusercontent.com/aristath/kirki-docs/e7a608753b4ff52c3d6ee4b3851f55e6c2c8ddd1/images/fields/radio-buttonset.gif)

```php
Kirki::add_field( '', array(
    'type'        => 'radio-buttonset',
    'settings'     => 'radio_buttonset_demo',
    'label'       => __( 'This is the label', 'kirki' ),
    'description' => __( 'This is the control description', 'kirki' ),
    'help'        => __( 'This is some extra help text.', 'kirki' ),
    'section'     => 'my_section',
    'default'     => '',
    'priority'    => 10,
    'choices'     => array(
        'option-1' => __( 'Option 1', 'kirki' ),
        'option-2' => __( 'Option 2', 'kirki' ),
        'option-3' => __( 'Option 3', 'kirki' ),
    ),
) );
```

The radio-buttonset fields are defined exactly like normal [[radio]] fields. The only difference is the way they are presented (as inline buttons).

> Please keep in mind that you should always use WordPress's i18n functions for your labels and descriptions so they are translatable. More information on WordPress's i18n functions can be found on the [WordPress Codex](https://codex.wordpress.org/I18n_for_WordPress_Developers).