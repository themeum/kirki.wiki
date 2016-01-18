![Kirki Toolkit Documentation](https://cloud.githubusercontent.com/assets/588688/10711934/9fe82206-7a93-11e5-8c6b-60e23a031c68.png)

Kirki automatically integrates with Google Fonts.

Though we have not included specific controls for these, we feel they are really not necessary. You are free to create `'select'` controls and on the `'choices'` argument use one of the following:

* `Kirki_Fonts::get_font_choices()`
	
	gets the list of fonts
* `Kirki_Fonts::get_google_font_subsets()`

	gets the list of google font subsets

This gives you the freedom to do whatever you want you them and manipulate them however you wish.

We recommend you use the `output` argument on your typography controls as well.
When you do so, Kirki will automatically generate not only the necessary CSS for your document but also the google fonts script needed to inject the font to your site.

In order to take advantage of this feature, you will have to define the `property` of the font-family control you have to `font-family`. If you add a control for the font-weight (it can be a slider control for example) then you will have to set the `property` of its `output` to `font-weight`. If you also add a control for the font subsets, then you will have to set the `property` of its `output to `font-subset`.

```php
/**
 * Create the settings
 */
Kirki::add_field( '', array(
	'type'     => 'select',
	'settings' => 'base_typography_font_family',
	'label'    => __( 'Font Family', 'example' ),
	'section'  => 'base_typography',
	'default'  => 'Roboto',
	'priority' => 20,
	'choices'  => Kirki_Fonts::get_font_choices(),
	'output'   => array(
		array(
			'element'  => 'body',
			'property' => 'font-family',
		),
	),
) );

Kirki::add_field( '', array(
	'type'        => 'multicheck',
	'settings'    => 'base_typography_subsets',
	'label'       => __( 'Google-Font subsets', 'example' ),
	'description' => __( 'The subsets used from Google\'s API.', 'example' ),
	'section'     => 'base_typography',
	'default'     => 'all',
	'priority'    => 22,
	'choices'     => Kirki_Fonts::get_google_font_subsets(),
	'output'      => array(
		array(
			'element'  => 'body',
			'property' => 'font-subset',
		),
	),
) );

Kirki::add_field( '', array(
	'type'     => 'slider',
	'settings' => 'base_typography_font_weight',
	'label'    => __( 'Font Weight', 'example' ),
	'section'  => 'base_typography',
	'default'  => 300,
	'priority' => 24,
	'choices'  => array(
		'min'  => 100,
		'max'  => 900,
		'step' => 100,
	),
	'output'   => array(
		array(
			'element'  => 'body',
			'property' => 'font-weight',
		),
	),
) );

Kirki::add_field( '', array(
	'type'      => 'slider',
	'settings'  => 'base_typography_font_size',
	'label'     => __( 'Font Size', 'example' ),
	'section'   => 'base_typography',
	'default'   => 14,
	'priority'  => 25,
	'choices'   => array(
		'min'   => 7,
		'max'   => 48,
		'step'  => 1,
	),
	'output' => array(
		array(
			'element'  => 'body',
			'property' => 'font-size',
			'units'    => 'px',
		),
	),
	'transport' => 'postMessage',
	'js_vars'   => array(
		array(
			'element'  => 'body',
			'function' => 'css',
			'property' => 'font-size',
			'units'    => 'px'
		),
	),
) );
```