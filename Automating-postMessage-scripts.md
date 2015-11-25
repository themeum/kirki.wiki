![Kirki Toolkit Documentation](https://cloud.githubusercontent.com/assets/588688/10711934/9fe82206-7a93-11e5-8c6b-60e23a031c68.png)

If you set `transport` to `postMessage` you can write your own scripts, or you can use the `js_vars` argument and let Kirki automatically create these for you.

It is defined as an array of arrays so you can specify multiple elements.

```php
Kirki::add_config( 'dummy_config' );

Kirki::add_field( 'dummy_config', array(
	'type'      => 'color',
	'settings'  => 'my_setting',
	'label'     => __( 'Text Color', 'translation_domain' ),
	'section'   => 'my_section',
	'default'   => 1,
	'priority'  => 1,
	'transport' => 'postMessage',
	'js_vars'   => array(
		array(
			'element'  => 'body',
			'function' => 'css',
			'property' => 'color',
		),
		array(
			'element'  => 'h1, h2, h3, h4',
			'function' => 'css',
			'property' => 'color',
		),
	)
) );
```

### `'element'`

The CSS element you want to affect

### `'function'`

Can be `'css'`,`'html'` or `'style'`, 

### `'property'`

If you set `'function'` to `'css'` then this will allow you to select what CSS you want applied to the selected `'element'`.

If you set `'function'` to `'style'` then this will add a `'style'`element to the `'head'`section of your Customizer live preview with styles set for `'element'` and `'property'`. Recommend if you want to live preview for example `'a:hover'`, pseudo-element or style changes that might conflict with existing styles.
