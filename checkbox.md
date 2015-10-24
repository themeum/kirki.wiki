![Kirki Toolkit Documentation](https://cloud.githubusercontent.com/assets/588688/10711934/9fe82206-7a93-11e5-8c6b-60e23a031c68.png)

You don't need Kirki to add a checkbox control.
You can do it using the WordPress Customizer API:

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

If you're adding a checkbox as part of a larger project that requires Kirki, then you can add your field using the Kirki API:

```php
Kirki::add_field( '', array(
    'type'        => 'checkbox',
    'settings'    => 'checkbox_demo',
    'label'       => __( 'This is the label', 'kirki' ),
    'description' => __( 'This is the control description', 'kirki' ),
    'help'        => __( 'This is some extra help text.', 'kirki' ),
    'section'     => 'my_section',
    'default'     => '1',
    'priority'    => 10,
) );
```

> Please keep in mind that you should always use WordPress's i18n functions for your labels and descriptions so they are translatable. More information on WordPress's i18n functions can be found on the [WordPress Codex](https://codex.wordpress.org/I18n_for_WordPress_Developers).