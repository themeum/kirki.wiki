# Field Arguments

In addition to control types, Kirki also adds a few extra arguments you can use.
The complete list of arguments you can use in your controls is as follows (click on one of them for more details):

* [`type`](#type) (Mandatory)
* [`settings`](#settings) (Mandatory)
* [`label`](#label)
* [`section`](#section) (Mandatory)
* [`default`](#default)
* [`priority`](#priority)
* [`description`](#description)
* [`help`](#help)
* [`choices`](#choices)
* [`output`](#output)
* [`transport`](#transport)
* [`sanitize_callback`](#sanitize_callback)
* [`js_vars`](#js_vars)

## type

```php
<?php
$controls[] = array(
	'type'     => 'text',
	'setting'  => 'my_setting',
	'label'    => __( 'My custom control' ),
	'section'  => 'my_section',
	'default'  => 'some-default-value',
	'priority' => 1,
);
?>
```

This argument is inherited from WordPress Core.

Using the `type` argument you can define what type of control you want to add.
It can be take any of these values:

* radio
* checkbox
* color
* dropdown-pages
* image
* select
* text
* textarea
* upload
* radio-image
* radio-buttonset
* background
* multicheck
* slider
* switch
* toggle
* sortable
* number

## settings

This argument is inherited from WordPress Core.

The `settings` argument has to be unique and it's what sets this setting apart from all other settings.

Make sure you use something short and meaningful.

**Only lowercase letters a-z and underscores are allowed.**

## label

This argument is inherited from WordPress Core.

The `label` argument allows you to set the "title" for this control.

It can be anything you want, but we strongly suggest you use the WordPress internationalization function `__()` to add your label. More info on internationalization can be found on the [WordPress Codes](http://codex.wordpress.org/I18n_for_WordPress_Developers)

## section

This argument is inherited from WordPress Core.

The `section` argument allows you to define in which section in the customizer this control will appear.
Its purpose is to add structure and hierarchy to your controls and allow you to better organize your options.

If you don't add a `section` argument to your control then WordPress will not render your control at all.

For more information on sections and organizing your customizer's structure, please read the [Panels & Sections](#panels-&-sections) section of these docs.

## default

This argument is inherited from WordPress Core.

Depending on the typo of control we're using this can be an integer, float, string, or even an array. See the [Field Types](#field-types) section for documentation on each field type separately.

## priority

This argument is inherited from WordPress Core.

The priority is an integer that helps you put your controls in the right order inside their sections.
Smaller priorities go to the top and larger priorities lower.

## description

This argument is inherited from WordPress Core.

Decriptions help us describe in more detail what the current control does. You can add any string you want, but we strongly suggest you use the WordPress internationalization function `__()` to add your label. More info on internationalization can be found on the [WordPress Codes](http://codex.wordpress.org/I18n_for_WordPress_Developers)


## help

Help, like description can be any string you want. If you add some help text here, it will be added on a tooltip that users can see on hover. It is an easy way to provide additional information and help without cluttering the screen.

## choices

This argument is inherited from WordPress Core.

Some controls require you to define choices.
These controls include:

* radio
	* `'choices' => array( 'id1' => 'label-1', 'id2' => 'label-2' )`
* select
	* `'choices' => array( 'id1' => 'label-1', 'id2' => 'label-2' )`
* radio-image
	* `'choices' => array( 'id1' => 'url-to-image-1', 'id2' => 'url-to-image-2' )`
* radio-buttonset
	* `'choices' => array( 'id1' => 'label-1', 'id2' => 'label-2' )`
* multicheck
	* `'choices' => array( 'id1' => 'label-1', 'id2' => 'label-2' )`
* slider
	* `'choices' => array( 'min' => '-100', 'max' => 100, 'step' => 0.01 )`
* sortable
	* `'choices' => array( 'id1' => 'label-1', 'id2' => 'label-2' )`

## output

> Using the `output` argument of a slider control to automatically apply CSS that changes the `border-top-width` of elements with the `variable-top-border` class, and also the `border-bottom-width` of elements with the `variable-bottom-border` class:

```php
<?php
$controls[] = array(
	'type'     => 'slider',
	'setting'  => 'my_setting',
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
);
?>
```

Using the `output` argument you can specify if you want Kirki to automatically generate and apply CSS for various elements of your page.
This is defined as an array of arrays and each array contains a CSS element, a CSS property, and - optionally - a unit.

Based on these values Kirki will then automatically generate the necessary CSS and properly enqueue it to the `<head>` of your document so that your changes take effect immediately without the need to write any additional code.

As `element` you define a CSS element in your document that you want to affect.

As `property` you can use any valid CSS property.

As `units` you can use any valid CSS unit (for example `px`, `em`, `rem` etc.)

## transport

This argument is inherited from WordPress Core.

`transport` is an optional argument. It can be either `refresh` or `postMessage`.

If left undefined, it will fallback to `refresh`.

There are plans to automatically generate the JS needed for this in future releases of the plugin, but for now you will have to manually write your own scripts if you want to use `postMessage`. More info can be found on [this post by Otto](http://ottopress.com/2012/how-to-leverage-the-theme-customizer-in-your-own-themes/).

## sanitize_callback

This argument is inherited from WordPress Core.

Kirki automatically sanitizes all fields according to their type so this is not necessary.

However if you need to add your own sanitization function you can do so here.

## js_vars

```php
<?php
$controls[] = array(
	'type'      => 'color',
	'setting'   => 'my_setting',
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
);
?>
```

If you set `transport` to `postMessage` you can write your own scripts, or you can use the `js_vars` argument and let Kirki automatically create these for you.

It is defined as an array of arrays so you can specify multiple elements.

### `'element'`

The CSS element you want to affect

### `'function'`

Can be `'css'` or `'html'`.

### `'property'`

If you set `'function'` to `'css'` then this will allow you to select what CSS you want applied to the selected `'element'`.