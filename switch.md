![Kirki Toolkit Documentation](https://cloud.githubusercontent.com/assets/588688/10711934/9fe82206-7a93-11e5-8c6b-60e23a031c68.png)

Using the WordPress Customizer API:
```php
function my_customizer( $wp_customize ) {

    $wp_customize->add_setting( 'my_setting', array(
        'type'    => 'theme_mod',
        'default' => '1',
    ) );

    $wp_customize->add_control( new Kirki_Controls_Switch_Control( $wp_customize, 'my_setting', array(
        'label'    => __( 'My Control', 'kirki' ),
        'section'  => 'my_section',
        'priority' => 10
    ) ) );

}
add_action( 'customize_register', 'my_customizer' );
```

Using the Kirki API:

```php
Kirki::add_field( '', array(
    'type'        => 'switch',
    'settings'     => 'switch_demo',
    'label'       => __( 'My Control', 'kirki' ),
    'section'     => 'my_section',
    'default'     => '1',
    'priority'    => 10,
) );
```

> Please keep in mind that you should always use WordPress's i18n functions for your labels and descriptions so they are translatable. More information on WordPress's i18n functions can be found on the [WordPress Codex](https://codex.wordpress.org/I18n_for_WordPress_Developers).