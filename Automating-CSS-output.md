![Kirki Toolkit Documentation](https://cloud.githubusercontent.com/assets/588688/10711934/9fe82206-7a93-11e5-8c6b-60e23a031c68.png)

Using the `output` argument you can specify if you want Kirki to automatically generate and apply CSS for various elements of your page.
This is defined as an array of arrays and each array contains a CSS element, a CSS property, and - optionally - a unit.

Based on these values Kirki will then automatically generate the necessary CSS and properly enqueue it to the `<head>` of your document so that your changes take effect immediately without the need to write any additional code.

> Using the `output` argument of a slider control to automatically apply CSS that changes the `border-top-width` of elements with the `variable-top-border` class, and also the `border-bottom-width` of elements with the `variable-bottom-border` class:

```php
Kirki::add_config( 'dummy_config' );

Kirki::add_field( 'dummy_config', array(
	'type'     => 'slider',
	'settings' => 'my_setting',
	'label'    => __( 'Border width', 'translation_domain' ),
	'section'  => 'my_section',
	'default'  => 1,
	'priority' => 1,
	'choices'  => array(
		'min'  => 0,
		'max'  => 20,
		'step' => 1,
	),
	'output' => array(
		array(
			'element'  => '.variable-top-border',
			'property' => 'border-top-width',
			'units'    => 'px',
		),
		array(
			'element'  => '.variable-bottom-border',
			'property' => 'border-bottom-width',
			'units'    => 'px',
		),
	),
) );
```
As `element` you define a CSS element in your document that you want to affect.

As `property` you can use any valid CSS property.

As `units` you can use any valid CSS unit (for example `px`, `em`, `rem` etc.)

If you only want the CSS to be output to your document's `<head>` when the value is not equal to the default value then you can do it like this:

```php
Kirki::add_config( 'dummy_config' );

Kirki::add_field( 'dummy_config', array(
    'type'     => 'slider',
    'settings' => 'my_setting',
    'label'    => __( 'Border width', 'translation_domain' ),
    'section'  => 'my_section',
    'default'  => 1,
    'priority' => 1,
    'choices'  => array(
        'min'  => 0,
        'max'  => 20,
        'step' => 1,
    ),
    'output' => ( '1' != Kirki::get_option( 'dummy_config', 'my_setting' ) ) ? array(
        array(
            'element'  => '.variable-top-border',
            'property' => 'border-top-width',
            'units'    => 'px',
        ),
        array(
            'element'  => '.variable-bottom-border',
            'property' => 'border-bottom-width',
            'units'    => 'px',
        ),
    ) : null,
) );
```
