![Kirki Toolkit Documentation](https://cloud.githubusercontent.com/assets/588688/10711934/9fe82206-7a93-11e5-8c6b-60e23a031c68.png)

WordPress Core already allows you to create a color control.
However the default control allows you to only select HEX colors. In some cases you may want to also allow your users to select RGBA colors so we have a `color-alpha` control that allows you to do just that.

The color controls available in Kirki are:

* color
* color-alpha

You can see them all in the screenshot below:

## Creating a `color` control

![color-control](https://cloud.githubusercontent.com/assets/588688/10713011/3389ada6-7ab5-11e5-9e1e-f4f72a408ab7.jpeg)

```php
Kirki::add_field( '', array(
    'type'        => 'color',
    'settings'    => 'color_demo',
    'label'       => __( 'This is the label', 'kirki' ),
    'description' => __( 'This is the control description', 'kirki' ),
    'help'        => __( 'This is some extra help text.', 'kirki' ),
    'section'     => 'my_section',
    'default'     => '#0088CC',
    'priority'    => 10,
) );
```

## Creating a `color-alpha` control

![color-alpha-control](https://cloud.githubusercontent.com/assets/588688/10713010/338604ee-7ab5-11e5-8dcb-75f940f3fcb0.jpeg)

Switches have the benefit of allowing users to select the opacity of a color and result in a HEX color if the opacity is set to 100%, or an rgba color if the opacity is less than 100%.

```php
Kirki::add_field( '', array(
    'type'        => 'color-alpha',
    'settings'    => 'color_alpha_demo',
    'label'       => __( 'My Control', 'kirki' ),
    'section'     => 'my_section',
    'default'     => 'rgba(30,67,0,0.7)',
    'priority'    => 10,
) );
```

## Known Issues:

`color-alpha` controls currently appear to be non-functional if there is not a single normal `color` control in the customizer.