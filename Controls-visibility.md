![Kirki Toolkit Documentation](https://cloud.githubusercontent.com/assets/588688/10711934/9fe82206-7a93-11e5-8c6b-60e23a031c68.png)

You can use the `required` argument to conditionally show or hide your controls in the customizer based on the values of other controls.

Internally this builds an `active_callback` function so if you specify an `active_callback` argument to your field, the `required` argument will no longer work as it will be overridden by your custom `active_callback` function.

In the example below we're first creating a config, then a section, and finally we add 3 fields to our customizer: a checkbox, a radio and finally a text control.

The text control will **only** be shown if the value of the checkbox is equal to 1 **and** the value of the radio control is not equal to `option-1`.

```php
Kirki::add_config( 'dummy_config' );

Kirki::add_section( 'my_section', array(
    'title'          => __( 'My Section' ),
    'priority'       => 10,
) );

Kirki::add_field( 'dummy_config', array(
	'type'      => 'checkbox',
	'settings'  => 'my_checkbox',
	'label'     => __( 'My Checkbox', 'translation_domain' ),
	'section'   => 'my_section',
	'default'   => 0,
	'priority'  => 10,
) );

Kirki::add_field( 'dummy_config', array(
	'type'      => 'radio',
	'settings'  => 'my_radio',
	'label'     => __( 'My Radio', 'translation_domain' ),
	'section'   => 'my_section',
	'default'   => 'option-1',
	'priority'  => 20,
	'choices'   => array(
		'option-1' => __( 'Option 1', 'translation_domain' ),
		'option-2' => __( 'Option 2', 'translation_domain' ),
		'option-3' => __( 'Option 3', 'translation_domain' )
	)
) );

Kirki::add_field( 'dummy_config', array(
	'type'      => 'text',
	'settings'  => 'my_setting',
	'label'     => __( 'Text Color', 'translation_domain' ),
	'section'   => 'my_section',
	'default'   => __( 'my default text here', 'translation_domain' ),
	'priority'  => 30,
	'required'  => array(
		array(
			'setting'  => 'my_checkbox',
			'operator' => '==',
			'value'    => 1,
		),
		array(
			'setting'  => 'my_radio',
			'operator' => '!=',
			'value'    => 'option-1',
		),
	)
) );
```
