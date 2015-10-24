![Kirki Toolkit Documentation](https://cloud.githubusercontent.com/assets/588688/10711934/9fe82206-7a93-11e5-8c6b-60e23a031c68.png)

```php
Kirki::add_field( '', array(
    'type'        => 'sortable',
    'settings'     => 'sortable_demo',
    'label'       => __( 'This is the label', 'kirki' ),
    'description' => __( 'This is the control description', 'kirki' ),
    'help'        => __( 'This is some extra help text.', 'kirki' ),
    'section'     => 'my_section',
    'default'     => array(
        'option3',
        'option1',
        'option4'
    ),
    'choices'     => array(
        'option1' => __( 'Option 1', 'kirki' ),
        'option2' => __( 'Option 2', 'kirki' ),
        'option3' => __( 'Option 3', 'kirki' ),
        'option4' => __( 'Option 4', 'kirki' ),
        'option5' => __( 'Option 5', 'kirki' ),
        'option6' => __( 'Option 6', 'kirki' ),
    ),
    'priority'    => 10,
) );
```

> Please keep in mind that you should always use WordPress's i18n functions for your labels and descriptions so they are translatable. More information on WordPress's i18n functions can be found on the [WordPress Codex](https://codex.wordpress.org/I18n_for_WordPress_Developers).