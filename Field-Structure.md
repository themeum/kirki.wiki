When you create a new field using the Kirki API, we automatically create the setting and the control for that field.

Below is a list of all the arguments you can use when creating a field as well as documentation on each of these arguments.

# Breakdown of a field creation call:

When creating fields you will have to use a syntax like this:

```php
Kirki::add_field( $config_id, $field_arguments )
```

* `$config_id`: string. See [Getting Started - Creating a configuration](https://github.com/aristath/kirki/wiki/Getting-Started#creating-a-configuration-for-your-project) for details. You can use the configuration to define how your project will save & handle data.
* `$field_arguments`: array. This is where you can define the properties of your field. Read below for a detailed breakdown of each argument.

# Field arguments

Depending on the control type you want to create, the arguments vary.

## Required arguments

The following arguments are required no matter what field type you create:

### `type`

**string - required**

You can use the `type` argument to define what sort of control you want to create. Kirki supports the following control types:

* checkbox
* color
* color-alpha
* custom
* dimension
* editor
* multicheck
* number
* palette
* preset
* radio
* radio-buttonset
* radio-image
* repeater
* select
* slider
* sortable
* spacing
* switch
* textarea
* toggle
* typography

### `settings`

**string - required**

You can use the `settings` argument to define the ID of your setting. This specifies how the setting will be saved in the WordPress database.

Example:

If you're using `theme_mods` for your fields and you define the `settings` argument of a field to be `my_setting`, then you can get the value of that field by using

```php
$value = get_theme_mod( 'my_setting', 'default_value' );
```

If you're using a separate option for each field then you can get the value of your field by using
```php
$value = get_option( 'my_setting', 'default_value' );
```

If you're using serialized options then your setting will be part of an array. In the example below we're assuming that all your settings are saved under an option called `my_option`, so you'll have to do something like this:
```php
$my_option_value = get_option( 'my_option', array() );
if ( ! isset( $my_option_value['my_setting'] ) ) {
    $value = 'default_value';
} else {
    $value = $my_option_value['my_setting'];
}
```

### `section`

**string - required**

You can use the `section` argument to define where you want this control to be rendered in your customizer. Without a valid section, fields will not be rendered at all.

### `default`

**boolean|string|array required**

Depending on the control type the default value can be a boolean, a string or an array. Please see the documentation of each field type separately to see what that field expects as value.

> Please keep in mind that you should always use WordPress's i18n functions for your texts so they are translatable. More information on WordPress's i18n functions can be found on the [WordPress Codex](https://codex.wordpress.org/I18n_for_WordPress_Developers).

### `priority`

**integer - required**

You can define a priority for your fields using the `priority` argument. This determines the order in which your controls are rendered inside their sections. lower numbers move a field to the top while larger values move a field to the bottom.

## Other arguments

### `label`

labels are the main title of a control. Though technically not an obligatory field, not including a label is highly unusual and should be avoided. All fields should have a title to help users identify what a control does.

> Please keep in mind that you should always use WordPress's i18n functions for your texts so they are translatable. More information on WordPress's i18n functions can be found on the [WordPress Codex](https://codex.wordpress.org/I18n_for_WordPress_Developers).

### `description`

Descriptions can be used to add instructions and solve some FAQs about your fields. You should use descriptions as much as you can so that the experience your users get are better and self-explanatory.

> Please keep in mind that you should always use WordPress's i18n functions for your texts so they are translatable. More information on WordPress's i18n functions can be found on the [WordPress Codex](https://codex.wordpress.org/I18n_for_WordPress_Developers).

### `tooltip`

Using the `tooltip` argument you can add tooltips to your controls. We recommend using descriptions instead of tooltips as descriptions are always visible while tooltips require the user to hover the `( i )` icon next to the control in order to see the details. However, in some cases where you want to add a simple description and then some additional information that will solve a few questions from users you can use the tooltips to solve that issue.

Note: This argument was called `help` in versions < 2.2.
For backwards-compatibility purposes we're keeping compatibility with the `help` argument but we would advise you to migrate your code to the new argument.

> Please keep in mind that you should always use WordPress's i18n functions for your texts so they are translatable. More information on WordPress's i18n functions can be found on the [WordPress Codex](https://codex.wordpress.org/I18n_for_WordPress_Developers).

### `choices`

**array**

Some field types require you to define choices. Examples of such control types are radios & select controls.

Choices are defined as an array. Please see the documentation of each field type for details and examples on how to use the `choices` argument for the field that you're using.

### `output`

You can use the `output` argument to have Kirki automatically generate CSS for you.
`output` is defined as an array of arrays like this:

```php
'output' => array(
	array(
		'element'           => 'body',
		'property'          => 'font-size',
		'units'             => 'px',
	),
	array(
		'element'           => 'body a',
		'property'          => 'font-size',
		'sanitize_callback' => 'my_custom_function',
		'media_query'       => '@media (max-width: 600px)',
		'prefix'            => '',
		'suffix'            => ' !important',
		'units'             => 'px',
	)
)
```

### `transport`

You can use the `transport` argument to define how your options will be applied to the preview. There are 2 choices available: `refresh` and `postMessage`. If you use the `postMessage` method, you can either write your own Javascript to change things in the preview area or use the `js_vars` argument.
If you decide to write your own scripts, we advise you to first read [this post on developer.wordpress.org](https://developer.wordpress.org/themes/advanced-topics/customizer-api/#using-postmessage-for-improved-setting-previewing) as well as this [blog post on Otto's blog](http://ottopress.com/2012/how-to-leverage-the-theme-customizer-in-your-own-themes/).

### `js_vars`

**IMPORTANT NOTE: We plan to deprecate `js_vars` in a future release and have scripts auto-generated when possible from the `output` argument.**

You can use the `js_vars` argument to let Kirki auto-generate the scripts required for your controls if you want to use the `postMessage` method.
The format is similar to that used in the `output` argument, with the addition of a `function` argument:

```php
'js_vars' => array(
	array(
		'element'     => 'body',
		'property'    => 'font-size',
		'units'       => 'px',
		'function'    => 'css',
	),
	array(
		'element'     => 'body a',
		'property'    => 'font-size',
		'prefix'      => '',
		'suffix'      => ' !important',
		'units'       => 'px',
		'function'    => 'css',
	),
)
```

### `required`

You can use the `required` argument to define field dependencies.
In other words, if you want to show or hide a field conditionally based on the values of other controls in the customizer you can use something like this:

```php
'required'    => array(
	array(
		'setting'  => 'checkbox_demo',
		'operator' => '==',
		'value'    => true,
	),
),
```

It is formatted as an array of arrays so you can add multiple dependencies.
As `operator` you can use any of the following:
* `===` : uses PHP's `===` to evaluate the value
* `==`, `=`, `equal`, `equals` : uses PHP's `==` to evaluate the value
* `!==1 : uses PHP's `!==` to evaluate the value
* `!=`, `not equal` : uses PHP's `!==` to evaluate the value
* `>=`, `greater or equal`, `equal or greater` : uses PHP's `>=` to evaluate the value
* `<=`, `smaller or equal`, `equal or smaller`: uses PHP's `<=` to evaluate the value
* `>`, `greater` : uses PHP's `>` to evaluate the value
* `<`, `smaller` : uses PHP's `<` to evaluate the value
* `contains`, `in` : If the context is an array then we'll check if the value defined exists in the array (using PHP's [`in_array()`](http://php.net/manual/en/function.in-array.php) function. If on the other hand the context is a string then we'll check if the string contains the value defined using PHP's [`strpos()`](http://php.net/manual/en/function.strpos.php) and checking not the position of the string but whether the result returns `false` or not (using `===` for safety).