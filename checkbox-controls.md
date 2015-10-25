<img src="https://cloud.githubusercontent.com/assets/588688/10711934/9fe82206-7a93-11e5-8c6b-60e23a031c68.png" style="width:300px;">

WordPress Core already allows you to create checkbox controls.
However in some cases you may want to enrich those, either to better convey your message, or to visually enrich the user experience.

The checkbox controls available in Kirki are:

* checkbox
* switch
* toggle

You can see them all in the screenshot below:

![checkbox-controls](https://cloud.githubusercontent.com/assets/588688/10712447/28d185f2-7aa4-11e5-8b4b-77c8c09c860c.jpeg)

## Creating a `checkbox` control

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

## Creating a `switch` control

Switches have the benefit of allowing you to change their labels.
In the example below we'll be using 'On' and 'Off', which are also the default values.
If you want to use 'On' and 'Off' you can just skip the `choices` argument altogether and use them just like a checkbox control just by changing the `type` to `switch`.

```php
Kirki::add_field( '', array(
    'type'        => 'switch',
    'settings'    => 'switch_demo',
    'label'       => __( 'My Control', 'kirki' ),
    'section'     => 'my_section',
    'default'     => '1',
    'priority'    => 10,
    'choices'     => array(
        'on'  => __( 'On', 'kirki' ),
        'off' => __( 'Off', 'kirki' ),
    ),
) );
```

## Creating a `toggle` control

```php
Kirki::add_field( '', array(
    'type'        => 'toggle',
    'settings'    => 'toggle_demo',
    'label'       => __( 'My Control', 'kirki' ),
    'section'     => 'my_section',
    'default'     => '1',
    'priority'    => 10,
) );
```
