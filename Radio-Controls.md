![Kirki Toolkit Documentation](https://cloud.githubusercontent.com/assets/588688/10711934/9fe82206-7a93-11e5-8c6b-60e23a031c68.png)

Radio controls can take a lot of forms:

* radio
* radio-buttonset
* radio-image
* palette

All of the above control types save their values as a simple string. You can define the available options using the `choices` argument and formating them as an array `key => label`.

## Creating a `radio` control

![simple-radio-control](https://cloud.githubusercontent.com/assets/588688/10713391/a44a7556-7ac5-11e5-9ceb-6ad7b5fbc73e.jpeg)

```php
Kirki::add_field( 'kirki_demo', array(
    'type'        => 'radio',
    'settings'    => 'radio_demo',
    'label'       => __( 'Radio Control', 'kirki-demo' ),
    'description' => __( 'A simple radio-inputs control.', 'kirki-demo' ),
    'help'        => __( 'This is a tooltip', 'kirki-demo' ),
    'section'     => 'radio',
    'default'     => 'red',
    'priority'    => 10,
    'choices'     => array(
        'red'   => __( 'Red', 'kirki-demo' ),
        'green' => __( 'Green', 'kirki-demo' ),
        'blue'  => __( 'Blue', 'kirki-demo' ),
    ),
) );
```

In case you need to add additional, long descriptions to your radio options you can use a format like this:

![radio-with-extra-descriptions](https://cloud.githubusercontent.com/assets/588688/10713390/9f999f00-7ac5-11e5-8e4a-96c14fabe3e4.jpeg)

```php
Kirki::add_field( 'kirki_demo', array(
    'type'        => 'radio',
    'settings'    => 'radio_demo',
    'label'       => __( 'Radio Control', 'kirki-demo' ),
    'description' => __( 'A simple radio-inputs control.', 'kirki-demo' ),
    'section'     => 'radio',
    'default'     => 'red',
    'priority'    => 10,
    'choices'     => array(
        'red'   => array(
            __( 'Red', 'kirki-demo' ),
            __( 'These are some extra details about Red', 'kirki' ),
        ),
        'green' => array(
            __( 'Green', 'kirki-demo' ),
            __( 'These are some extra details about Green', 'kirki' ),
        ),
        'blue'  => array(
            __( 'Blue', 'kirki-demo' ),
            __( 'These are some extra details about Blue', 'kirki' ),
        ),
    ),
) );
```

## Creating a `radio-buttonset` control

![radio-buttonset](https://cloud.githubusercontent.com/assets/588688/10713404/10c377c8-7ac6-11e5-81fb-16fbc94188fa.jpeg)

```php
Kirki::add_field( 'kirki_demo', array(
    'type'        => 'radio-buttonset',
    'settings'    => 'radio_buttonset_demo',
    'label'       => __( 'Radio-Buttonset Control', 'kirki-demo' ),
    'description' => __( 'This is a radio control styled as inline buttons. You can use this if you have few options with short titles that will fit in a single line.', 'kirki-demo' ),
    'section'     => 'radio',
    'default'     => 'green',
    'priority'    => 10,
    'choices'     => array(
        'red'   => __( 'Red', 'kirki-demo' ),
        'green' => __( 'Green', 'kirki-demo' ),
        'blue'  => __( 'Blue', 'kirki-demo' ),
    ),
) );
```

## Creating a `radio-image` control

![radio-image](https://cloud.githubusercontent.com/assets/588688/10713403/10bf1958-7ac6-11e5-9df1-6fa5e07f2fb8.jpeg)

```php
Kirki::add_field( 'kirki_demo', array(
    'type'        => 'radio-image',
    'settings'    => 'radio_image_demo',
    'label'       => __( 'Radio-Image Control', 'kirki' ),
    'description' => __( 'This is a radio control that allows you to define an image for every option is the array of choices in the field. Useful if you want for example to select a layout. You can even use the images included in the Kirki plugin for that, in the /assets/images directory.', 'kirki-demo' ),
    'section'     => 'radio',
    'default'     => 'left',
    'priority'    => 10,
    'choices'     => array(
        'left'   => admin_url() . '/images/align-left-2x.png',
        'center' => admin_url() . '/images/align-center-2x.png',
        'right'  => admin_url() . '/images/align-right-2x.png',
    ),
) );
```

## Creating a `palette` control

![palette](https://cloud.githubusercontent.com/assets/588688/10713402/10bb5ce6-7ac6-11e5-8f0f-0529a1e88a65.jpeg)

```php
Kirki::add_field( '', array(
    'type'        => 'palette',
    'settings'    => 'palette_demo',
    'label'       => __( 'Palette Control', 'kirki' ),
    'description' => __( 'This is basically a radio control. It allows you to define an array of colors that will be used in order to convey your message in a visually compelling way.', 'kirki-demo' ),
    'section'     => 'radio',
    'default'     => 'light',
    'priority'    => 10,
    'choices'     => array(
        'light' => array(
            '#ECEFF1',
            '#FFF176',
            '#4DD0E1',
        ),
        'dark' => array(
            '#37474F',
            '#F9A825',
            '#00ACC1',
        ),
    ),
) );
```
