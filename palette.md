![Kirki Toolkit Documentation](https://cloud.githubusercontent.com/assets/588688/10711934/9fe82206-7a93-11e5-8c6b-60e23a031c68.png)

```php
Kirki::add_field( '', array(
    'type'        => 'palette',
    'settings'     => 'custom_demo',
    'label'       => __( 'This is the label', 'kirki' ),
    'description' => __( 'This is the control description', 'kirki' ),
    'help'        => __( 'This is some extra help text.', 'kirki' ),
    'section'     => 'my_section',
    'default'     => 'red',
    'priority'    => 10,
    'choices'     => array(
        'red' => array(
            '#ef9a9a',
            '#f44336',
            '#ff1744',
        ),
        'pink' => array(
            '#fce4ec',
            '#f06292',
            '#e91e63',
            '#ad1457',
            '#f50057',
        ),
        'cyan' => array(
            '#e0f7fa',
            '#80deea',
            '#26c6da',
            '#0097a7',
            '#00e5ff',
        ),
    ),
) );
```

> Please keep in mind that you should always use WordPress's i18n functions for your labels and descriptions so they are translatable. More information on WordPress's i18n functions can be found on the [WordPress Codex](https://codex.wordpress.org/I18n_for_WordPress_Developers).