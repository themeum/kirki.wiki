![Kirki Toolkit Documentation](https://cloud.githubusercontent.com/assets/588688/10711934/9fe82206-7a93-11e5-8c6b-60e23a031c68.png)

Numeric controls include:
* number
* slider

## Creating a `number` control

![number-control](https://cloud.githubusercontent.com/assets/588688/10715422/34f18d2a-7b1f-11e5-99f8-d738de4c32dd.jpeg)

```php
Kirki::add_field( '', array(
    'type'        => 'number',
    'settings'    => 'number_demo',
    'label'       => __( 'This is the label', 'kirki' ),
    'description' => __( 'This is the control description', 'kirki' ),
    'help'        => __( 'This is some extra help text.', 'kirki' ),
    'section'     => 'my_section',
    'default'     => 42,
    'priority'    => 10,
) );
```

## Creating a `slider` control

![slider-control](https://cloud.githubusercontent.com/assets/588688/10715421/34d0d116-7b1f-11e5-8e74-1a87701e495c.jpeg)

```php
Kirki::add_field( '', array(
    'type'        => 'slider',
    'settings'    => 'slider_demo',
    'label'       => __( 'This is the label', 'kirki' ),
    'description' => __( 'This is the control description', 'kirki' ),
    'help'        => __( 'This is some extra help text.', 'kirki' ),
    'section'     => 'my_section',
    'default'     => 20,
    'priority'    => 10,
    'choices'     => array(
        'min'  => -100,
        'max'  => 100,
        'step' => 10
    ),
) );
```
