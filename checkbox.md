![Kirki Toolkit Documentation](https://cloud.githubusercontent.com/assets/588688/10711934/9fe82206-7a93-11e5-8c6b-60e23a031c68.png)

![Checkbox Field](https://raw.githubusercontent.com/aristath/kirki-docs/e7a608753b4ff52c3d6ee4b3851f55e6c2c8ddd1/images/fields/checkbox.gif)

Using the WordPress Customizer API:
```php
function my_customizer( $wp_customize ) {

    $wp_customize->add_setting( 'my_setting', array(
        'type'    => 'theme_mod',
        'default' => '1',
    ) );

    $wp_customize->add_control( 'my_setting', array(
        'type'     => 'checkbox',
        'priority' => 10,
        'section'  => 'my_section', // Required, core or custom.
        'label'    => __( 'My Control', 'kirki' ),
    ) );

}
add_action( 'customize_register', 'my_customizer' );
```
Using the Kirki API:

```php
Kirki::add_field( '', array(
    'type'        => 'checkbox',
    'settings'     => 'checkbox_demo',
    'label'       => __( 'This is the label', 'kirki' ),
    'description' => __( 'This is the control description', 'kirki' ),
    'help'        => __( 'This is some extra help text.', 'kirki' ),
    'section'     => 'my_section',
    'default'     => '1',
    'priority'    => 10,
) );
```

> Please keep in mind that you should always use WordPress's i18n functions for your labels and descriptions so they are translatable. More information on WordPress's i18n functions can be found on the [WordPress Codex](https://codex.wordpress.org/I18n_for_WordPress_Developers).