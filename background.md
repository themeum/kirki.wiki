![Background Field](https://raw.githubusercontent.com/aristath/kirki-docs/master/source/images/fields/background.gif)

```php
Kirki::add_field( '', array(
    'type'        => 'background',
    'setting'     => 'background_demo',
    'label'       => __( 'This is the label', 'kirki' ),
    'description' => __( 'This is the control description', 'kirki' ),
    'help'        => __( 'This is some extra help text.', 'kirki' ),
    'section'     => 'my_section',
    'default'     => array(
        'color'    => 'rgba(25,170,141,0.7)',
        'image'    => '',
        'repeat'   => 'no-repeat',
        'size'     => 'cover',
        'attach'   => 'fixed',
        'position' => 'left-top',
        'opacity'  => 100
    ),
    'priority'    => 10,
    'output'      => '.hentry',
) );
```

The `background` fields have an array for default values.

**Important**: read the [[default#background]] argument documentation for this field.

**Important**: Unlike all other fields, the background field does not accept an array on the `output` argument but a string containing the css elements where we want to apply the background.

> Please keep in mind that you should always use WordPress's i18n functions for your labels and descriptions so they are translatable. More information on WordPress's i18n functions can be found on the [WordPress Codex](https://codex.wordpress.org/I18n_for_WordPress_Developers).