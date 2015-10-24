![Kirki Toolkit Documentation](https://cloud.githubusercontent.com/assets/588688/10711934/9fe82206-7a93-11e5-8c6b-60e23a031c68.png)

Using the WordPress Customizer API:
```php
function my_customizer( $wp_customize ) {

    $wp_customize->add_setting( 'my_setting', array(
        'type'    => 'theme_mod',
        'default' => array( 'option-1 ),
    ) );

    $wp_customize->add_control( new Kirki_Controls_MultiCheck_Control( $wp_customize, 'my_setting', array(
        'label'   => __( 'My Control', 'kirki' ),
        'section' => 'my_section',
        'choices' => array(
            'option-1' => __( 'Option 1', 'kirki' ),
            'option-2' => __( 'Option 2', 'kirki' ),
            'option-3' => __( 'Option 3', 'kirki' ),
            'option-4' => __( 'Option 4', 'kirki' ),
            'option-5' => __( 'Option 5', 'kirki' ),
        ),
        'sanitize_callback' => array( 'Kirki_Sanitize', 'multicheck' ),
    ) ) );

}
add_action( 'customize_register', 'my_customizer' );
```

Using the Kirki API:

```php
Kirki::add_field( '', array(
    'type'        => 'multicheck',
    'settings'     => 'my_setting',
    'label'       => __( 'My Control', 'kirki' ),
    'section'     => 'my_section',
    'default'     => 'option-1',
    'priority'    => 10,
    'choices'     => array(
        'option-1' => __( 'Option 1', 'kirki' ),
        'option-2' => __( 'Option 2', 'kirki' ),
        'option-3' => __( 'Option 3', 'kirki' ),
        'option-4' => __( 'Option 4', 'kirki' ),
        'option-5' => __( 'Option 5', 'kirki' ),
    ),
) );
```

On Multicheck fields, you can specify the options that will be available to your users by editing the `choices` argument and specifying an array of options in the form of `key => label`.

> Please keep in mind that you should always use WordPress's i18n functions for your labels and descriptions so they are translatable. More information on WordPress's i18n functions can be found on the [WordPress Codex](https://codex.wordpress.org/I18n_for_WordPress_Developers).