# Field Types

> Default WordPress method for adding a setting and a control:

```php
<?php
/**
 * Register and add a text setting
 */
function my_custom_text_setting( $wp_customize ) {

	// Register the setting
	$wp_customize->add_setting( 'my_setting', array(
		'default'        => 'some-default-value',
		'type'           => 'theme_mod',
		'capability'     => 'edit_theme_options',
	) );

	// Add the control
	$wp_customize->add_control( 'my_setting', array(
		'label'       => __( 'My custom control', 'translation_domain' ),
		'section'     => 'my_section',
		'settings'    => 'my_setting',
		'type'        => 'text',
		'priority'    => 1
    ) );
}
add_action( 'customize_register', 'my_custom_text_setting' );
?>
```

> Exactly the same as before, but this time using Kirki:

```php
<?php
/**
 * Create the setting
 */
function my_custom_field( $fields ) {

	$fields[] = array(
		'type'     => 'text',
		'setting'  => 'my_setting',
		'label'    => __( 'My custom field', 'translation_domain' ),
		'section'  => 'my_section',
		'default'  => 'some-default-value',
		'priority' => 1,
	);

	return $fields;
}
add_filter( 'kirki/fields', 'my_custom_field' );
?>
```

WordPress core allows you to add a lot of fields in your customizer. This way you can add options to your theme without using an options framework like you needed a few years ago.

We recommend you read [this blog post from Otto](ottopress.com/2012/how-to-leverage-the-theme-customizer-in-your-own-themes/) to learn the basics of how to use the WordPress customizer.

Kirki allows you to use these field types:

* * radio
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
* custom
* palette
* editor

For more information about each field type please keep reading below.

## Radio field

```php
<?php
$fields[] = array(
    'type'        => 'radio',
    'setting'     => 'radio_demo',
    'label'       => __( 'This is the label', 'kirki' ),
    'description' => __( 'This is the control description', 'kirki' ),
    'help'        => __( 'This is some extra help. You can use this to add some additional instructions for users. The main description should go in the "description" of the field, this is only to be used for help tips.', 'kirki' ),
    'section'     => 'radio_section',
    'default'     => 'option-1',
    'priority'    => 10,
    'choices'     => array(
        'option-1' => __( 'Option 1', 'kirki' ),
        'option-2' => __( 'Option 2', 'kirki' ),
        'option-3' => __( 'Option 3', 'kirki' ),
        'option-4' => __( 'Option 4', 'kirki' ),
    ),
);
?>
```

![animated image of a radio field](/images/fields/radio.gif)

On Radio fields, you can specify the options that will be available to your users by editing the `choices` argument and specifying an array of options in the form of `key => label`.

<small>Please keep in mind that you should always use WordPress's i18n functions for your labels and descriptions so they are translatable. More information on WordPress's i18n functions can be found on the [WordPress Codex](https://codex.wordpress.org/I18n_for_WordPress_Developers).

More information and details about the other arguments of this field can be found on the [Field Arguments](#field-arguments) section of these docs.</small>

## Checkbox field

```php
<?php
$fields[] = array(
    'type'        => 'checkbox',
    'setting'     => 'checkbox_demo',
    'label'       => __( 'This is the label', 'kirki' ),
    'description' => __( 'This is the control description', 'kirki' ),
    'help'        => __( 'This is some extra help. You can add whatever you want here.', 'kirki' ),
    'section'     => 'checkbox_section',
    'default'     => 1,
    'priority'    => 10,
);
?>
```

![animated image of a checkbox field](/images/fields/checkbox.gif)

Checkbox fields can either be on, or off. As a result, the `default` argument can be defined as `1` (on) or `0` (off) and used as an integer and not a string (without any quotes).

<small>Please keep in mind that you should always use WordPress's i18n functions for your labels and descriptions so they are translatable. More information on WordPress's i18n functions can be found on the [WordPress Codex](https://codex.wordpress.org/I18n_for_WordPress_Developers).

More information and details about the other arguments of this field can be found on the [Field Arguments](#field-arguments) section of these docs.</small>

## Color Field

```php
<?php
$fields[] = array(
    'type'        => 'color',
    'setting'     => 'color_demo',
    'label'       => __( 'This is the label', 'kirki' ),
    'description' => __( 'This is the control description', 'kirki' ),
    'help'        => __( 'This is some extra help.', 'kirki' ),
    'section'     => 'color_section',
    'default'     => '#fff',
    'priority'    => 10,
);
?>
```

![animated image of a color field](/images/fields/color.gif)

To add a color field, you will have to define its `type` as `color` and define a hexadecimal value as `default`.

The default value is defined as a string: `'#de3495'`

<small>Please keep in mind that you should always use WordPress's i18n functions for your labels and descriptions so they are translatable. More information on WordPress's i18n functions can be found on the [WordPress Codex](https://codex.wordpress.org/I18n_for_WordPress_Developers).

More information and details about the other arguments of this field can be found on the [Field Arguments](#field-arguments) section of these docs.</small>

## Color-Alpha Field

```php
<?php
// Set type to 'color-alpha'
// if you want to use a hex value as default
$fields[] = array(
    'type'        => 'color-alpha',
    'setting'     => 'color_demo',
    'label'       => __( 'This is the label', 'kirki' ),
    'description' => __( 'This is the control description', 'kirki' ),
    'help'        => __( 'This is some extra help.', 'kirki' ),
    'section'     => 'color_section',
    'default'     => '#fff',
    'priority'    => 10,
);

// Set type to 'color-alpha' OR 'color'
// if you want to use an rgba value as default
$fields[] = array(
    'type'        => 'color',
    'setting'     => 'color_demo_alpha',
    'label'       => __( 'This is the label', 'kirki' ),
    'description' => __( 'This is the control description', 'kirki' ),
    'help'        => __( 'This is some extra help.', 'kirki' ),
    'section'     => 'color_section',
    'default'     => 'rgba(34,85,100,.4)',
    'priority'    => 10,
);
?>
```

![animated image of a color-alpha field](/images/fields/color-alpha.gif)

If your default value is an rgba value, then you can use either the `color` or the `color-alpha` values as the field `type`.
If your default value is a hex value, then you will have to specify `color-alpha` as the field `type`.

<small>Please keep in mind that you should always use WordPress's i18n functions for your labels and descriptions so they are translatable. More information on WordPress's i18n functions can be found on the [WordPress Codex](https://codex.wordpress.org/I18n_for_WordPress_Developers).

More information and details about the other arguments of this field can be found on the [Field Arguments](#field-arguments) section of these docs.</small>

## Dropdown-Pages Field

Exactly the same as [select](#select-field) fields. The only difference is that the field `type` is defined as `dropdown-pages`.

The default value for dropdown-pages controls can be a page ID (integer).

example: `'default' => 42,`

<small>Please keep in mind that you should always use WordPress's i18n functions for your labels and descriptions so they are translatable. More information on WordPress's i18n functions can be found on the [WordPress Codex](https://codex.wordpress.org/I18n_for_WordPress_Developers).

More information and details about the other arguments of this field can be found on the [Field Arguments](#field-arguments) section of these docs.</small>

## Image Field

```php
<?php
$fields[] = array(
    'type'        => 'image',
    'setting'     => 'image_demo',
    'label'       => __( 'This is the label', 'kirki' ),
    'description' => __( 'This is the control description', 'kirki' ),
    'help'        => __( 'This is some extra help.', 'kirki' ),
    'section'     => 'image_section',
    'default'     => '',
    'priority'    => 10,
);
?>
```

![animated image of an image field](/images/fields/image.gif)

If you want to define a default value as an image, then you will have to add a string containing the full URL to that image.

<small>Please keep in mind that you should always use WordPress's i18n functions for your labels and descriptions so they are translatable. More information on WordPress's i18n functions can be found on the [WordPress Codex](https://codex.wordpress.org/I18n_for_WordPress_Developers).

More information and details about the other arguments of this field can be found on the [Field Arguments](#field-arguments) section of these docs.</small>

## Select Field

```php
<?php
$fields[] = array(
    'type'        => 'select',
    'setting'     => 'select_demo',
    'label'       => __( 'This is the label', 'kirki' ),
    'description' => __( 'This is the control description', 'kirki' ),
    'help'        => __( 'This is some extra help. You can use this to add some additional instructions for users.', 'kirki' ),
    'section'     => 'select_section',
    'default'     => 'option-1',
    'priority'    => 10,
    'choices'     => array(
        'option-1' => __( 'Option 1', 'kirki' ),
        'option-2' => __( 'Option 2', 'kirki' ),
        'option-3' => __( 'Option 3', 'kirki' ),
        'option-4' => __( 'Option 4', 'kirki' ),
    ),
);
?>
```

![animated image of a select field](/images/fields/select.gif)

<small>Please keep in mind that you should always use WordPress's i18n functions for your labels and descriptions so they are translatable. More information on WordPress's i18n functions can be found on the [WordPress Codex](https://codex.wordpress.org/I18n_for_WordPress_Developers).

More information and details about the other arguments of this field can be found on the [Field Arguments](#field-arguments) section of these docs.</small>

## Text Field

```php
<?php
$fields[] = array(
    'type'        => 'text',
    'setting'     => 'text_demo',
    'label'       => __( 'This is the label', 'kirki' ),
    'description' => __( 'This is the control description', 'kirki' ),
    'help'        => __( 'This is some extra help. You can use this to add some additional instructions for users.', 'kirki' ),
    'section'     => 'text_section',
    'default'     => 'This is some default text',
    'priority'    => 10,
);
?>
```

![animated image of a text field](/images/fields/text.gif)

The default value for text controls can be any string you want.

example: `'default' => 'This is some default text',`

<small>Please keep in mind that you should always use WordPress's i18n functions for your labels and descriptions so they are translatable. More information on WordPress's i18n functions can be found on the [WordPress Codex](https://codex.wordpress.org/I18n_for_WordPress_Developers).

More information and details about the other arguments of this field can be found on the [Field Arguments](#field-arguments) section of these docs.</small>

## Textarea Field

```php
<?php
$controls[] = array(
    'type'        => 'textarea',
    'setting'     => 'textarea_demo',
    'label'       => __( 'This is the label', 'kirki' ),
    'description' => __( 'This is the control description', 'kirki' ),
    'help'        => __( 'This is some extra help. You can use this to add some additional instructions for users. The main description should go in the "description" of the field, this is only to be used for help tips.', 'kirki' ),
    'section'     => 'textarea_section',
    'default'     => 'This is some default text',
    'priority'    => 10,
);
?>
```

![animated image of a textarea field](/images/fields/textarea.gif)

The default value for text controls can be any string you want.

example: `'default' => 'This is some default text',`

<small>Please keep in mind that you should always use WordPress's i18n functions for your labels and descriptions so they are translatable. More information on WordPress's i18n functions can be found on the [WordPress Codex](https://codex.wordpress.org/I18n_for_WordPress_Developers).

More information and details about the other arguments of this field can be found on the [Field Arguments](#field-arguments) section of these docs.</small>

## Upload Field

```php
<?php
$fields[] = array(
    'type'        => 'upload',
    'setting'     => 'upload_demo',
    'label'       => __( 'This is the label', 'kirki' ),
    'description' => __( 'This is the control description', 'kirki' ),
    'help'        => __( 'This is some extra help.', 'kirki' ),
    'section'     => 'upload_section',
    'default'     => '',
    'priority'    => 10,
);
?>
```

Similar to the [`image`](#image-field) field but accepts other file types.

<small>Please keep in mind that you should always use WordPress's i18n functions for your labels and descriptions so they are translatable. More information on WordPress's i18n functions can be found on the [WordPress Codex](https://codex.wordpress.org/I18n_for_WordPress_Developers).

More information and details about the other arguments of this field can be found on the [Field Arguments](#field-arguments) section of these docs.</small>

## Radio-Image Field

```php
<?php
$fields[] = array(
    'type'        => 'radio-image',
    'setting'     => 'radio_image_demo',
    'label'       => __( 'This is the label', 'kirki' ),
    'description' => __( 'This is the control description', 'kirki' ),
    'help'        => __( 'This is some extra help. You can use this to add some additional instructions for users. The main description should go in the "description" of the field, this is only to be used for help tips.', 'kirki' ),
    'section'     => 'radio_image_section',
    'default'     => 'option-1',
    'priority'    => 10,
    'choices'     => array(
        'option-1' => admin_url() . '/images/align-left-2x.png',
        'option-2' => admin_url() . '/images/align-center-2x.png',
        'option-3' => admin_url() . '/images/align-right-2x.png',
    ),
);
?>
```

![animated image of a radio-image field](/images/fields/radio-image.gif)

The `choices` argument is an array containing the keys of the options and the URLs to your images. It is defined essentially exactly like a normal [radio field](#radio-field) the only difference is that instead of a label for each option we use a URL.

<small>Please keep in mind that you should always use WordPress's i18n functions for your labels and descriptions so they are translatable. More information on WordPress's i18n functions can be found on the [WordPress Codex](https://codex.wordpress.org/I18n_for_WordPress_Developers).

More information and details about the other arguments of this field can be found on the [Field Arguments](#field-arguments) section of these docs.</small>

## Radio-Buttonset Field

```php
<?php
$fields[] = array(
    'type'        => 'radio-buttonset',
    'setting'     => 'radio_buttonset_demo',
    'label'       => __( 'This is the label', 'kirki' ),
    'description' => __( 'This is the control description', 'kirki' ),
    'help'        => __( 'This is some extra help. You can use this to add some additional instructions for users. The main description should go in the "description" of the field, this is only to be used for help tips.', 'kirki' ),
    'section'     => 'radio_buttonset_section',
    'default'     => 'option-1',
    'priority'    => 10,
    'choices'     => array(
        'option-1' => __( 'Option 1', 'kirki' ),
        'option-2' => __( 'Option 2', 'kirki' ),
        'option-3' => __( 'Option 3', 'kirki' ),
    ),
);
?>
```

![animated image of a radio-buttonset field](/images/fields/radio-buttonset.gif)

The radio-buttonset fields are defined exactly exactly like normal [radio](#radio-field) fields. The only difference is the way they are presented (as inline buttons).

<small>Please keep in mind that you should always use WordPress's i18n functions for your labels and descriptions so they are translatable. More information on WordPress's i18n functions can be found on the [WordPress Codex](https://codex.wordpress.org/I18n_for_WordPress_Developers).

More information and details about the other arguments of this field can be found on the [Field Arguments](#field-arguments) section of these docs.</small>

## Background Field

```php
<?php
$fields[] = array(
    'type'        => 'background',
    'setting'     => 'background_demo',
    'label'       => __( 'This is the label', 'kirki' ),
    'description' => __( 'This is the control description', 'kirki' ),
    'help'        => __( 'This is some extra help. You can use this to add some additional instructions for users. The main description should go in the "description" of the field, this is only to be used for help tips.', 'kirki' ),
    'section'     => 'background_section',
    'default'     => array(
        'color'    => 'rgba(25,170,141,0.7)',
        'image'    => '',
        'repeat'   => 'no-repeat',
        'size'     => 'cover',
        'attach'   => 'fixed',
        'position' => 'left-top',
        'opacity'  => 100
    ),
    'priority'    => 10,
    'output'      => '.hentry',
);
?>
```

![animated image of a background field](/images/fields/background.gif)

The default value for background controls is an array:

* `color`: (string) hex or rgba of the color we want to use. If an rgba value is used then the [color-alpha](#color-alpha-field) field will be used and if a hex value is used as default then a [color](#colo-field) field will be used instead.
* `image`: (string), URL of the file we want to use for background. Leave empty if you don't want to set a default image.
* `repeat`: (string) can be one of the following:
	* `no-repeat`
	* `repeat`
	* `repeat-x`
	* `repeat-y`
	* `inherit`.
* `size`: (string) can be one of the following:
	* `inherit`
	* `cover`
	* `contain`
* `attach`: (string) can be one of the following:
	* `inherit`
	* `fixed`
	* `scroll`
* `position`: (string) can be one of the following:
	* `left-top`
	* `left-center`
	* `left-bottom`
	* `right-top`
	* `right-center`
	* `right-bottom`
	* `center-top`
	* `center-center`
	* `center-bottom`
* `opacity`: (integer) any number from 0 to 100. 0 is completely opaque, 100 is solid.

**CAUTION**: If you don't need to include all the controls for a background, then you can simply removing the default value for that property. Once you do, the corresponding control will be completely removed.

<small>Please keep in mind that you should always use WordPress's i18n functions for your labels and descriptions so they are translatable. More information on WordPress's i18n functions can be found on the [WordPress Codex](https://codex.wordpress.org/I18n_for_WordPress_Developers).

More information and details about the other arguments of this field can be found on the [Field Arguments](#field-arguments) section of these docs.</small>

## Multicheck Field

```php
<?php
$controls[] = array(
    'type'        => 'multicheck',
    'setting'     => 'multicheck_demo',
    'label'       => __( 'This is the label', 'kirki' ),
    'description' => __( 'This is the control description', 'kirki' ),
    'help'        => __( 'This is some extra help. You can use this to add some additional instructions for users. The main description should go in the "description" of the field, this is only to be used for help tips.', 'kirki' ),
    'section'     => 'multicheck_section',
    'default'     => array(
        'option-1',
        'option-2'
    ),
    'priority'    => 10,
    'choices'     => array(
        'option-1' => __( 'Option 1', 'kirki' ),
        'option-2' => __( 'Option 2', 'kirki' ),
        'option-3' => __( 'Option 3', 'kirki' ),
        'option-4' => __( 'Option 4', 'kirki' ),
    ),
);
?>
```

documentation pending

<small>Please keep in mind that you should always use WordPress's i18n functions for your labels and descriptions so they are translatable. More information on WordPress's i18n functions can be found on the [WordPress Codex](https://codex.wordpress.org/I18n_for_WordPress_Developers).

More information and details about the other arguments of this field can be found on the [Field Arguments](#field-arguments) section of these docs.</small>

## Slider Field

```php
<?php
$controls[] = array(
    'type'        => 'slider',
    'setting'     => 'slider_demo',
    'label'       => __( 'This is the label', 'kirki' ),
    'description' => __( 'This is the control description', 'kirki' ),
    'help'        => __( 'This is some extra help. You can use this to add some additional instructions for users. The main description should go in the "description" of the field, this is only to be used for help tips.', 'kirki' ),
    'section'     => 'slider_section',
    'default'     => 20,
    'priority'    => 10,
    'choices'     => array(
        'min'  => -100,
        'max'  => 100,
        'step' => 10
    ),
);
?>
```
documentation pending

<small>Please keep in mind that you should always use WordPress's i18n functions for your labels and descriptions so they are translatable. More information on WordPress's i18n functions can be found on the [WordPress Codex](https://codex.wordpress.org/I18n_for_WordPress_Developers).

More information and details about the other arguments of this field can be found on the [Field Arguments](#field-arguments) section of these docs.</small>

## Switch Field

```php
<?php
$controls[] = array(
    'type'        => 'switch',
    'setting'     => 'switch_demo',
    'label'       => __( 'This is the label', 'kirki' ),
    'description' => __( 'This is the control description', 'kirki' ),
    'help'        => __( 'This is some extra help. You can use this to add some additional instructions for users. The main description should go in the "description" of the field, this is only to be used for help tips.', 'kirki' ),
    'section'     => 'switch_section',
    'default'     => 0,
    'priority'    => 10,
);
?>
```

documentation pending

<small>Please keep in mind that you should always use WordPress's i18n functions for your labels and descriptions so they are translatable. More information on WordPress's i18n functions can be found on the [WordPress Codex](https://codex.wordpress.org/I18n_for_WordPress_Developers).

More information and details about the other arguments of this field can be found on the [Field Arguments](#field-arguments) section of these docs.</small>

## Toggle Field

```php
<?php
$controls[] = array(
    'type'        => 'switch',
    'setting'     => 'switch_demo_2',
    'label'       => __( 'This is the label', 'kirki' ),
    'description' => __( 'This is the control description', 'kirki' ),
    'help'        => __( 'This is some extra help. You can use this to add some additional instructions for users. The main description should go in the "description" of the field, this is only to be used for help tips.', 'kirki' ),
    'section'     => 'switch_section',
    'default'     => 1,
    'priority'    => 10,
);
?>
```
documentation pending

<small>Please keep in mind that you should always use WordPress's i18n functions for your labels and descriptions so they are translatable. More information on WordPress's i18n functions can be found on the [WordPress Codex](https://codex.wordpress.org/I18n_for_WordPress_Developers).

More information and details about the other arguments of this field can be found on the [Field Arguments](#field-arguments) section of these docs.</small>

## Sortable Field

```php
<?php
$controls[] = array(
    'type'        => 'sortable',
    'setting'     => 'sortable_demo',
    'label'       => __( 'This is the label', 'kirki' ),
    'description' => __( 'This is the control description', 'kirki' ),
    'help'        => __( 'This is some extra help. You can use this to add some additional instructions for users. The main description should go in the "description" of the field, this is only to be used for help tips.', 'kirki' ),
    'section'     => 'sortable_section',
    'default'     => array(
        'option3',
        'option1',
        'option4'
    ),
    'priority'    => 10,
    'choices'     => array(
        'option1' => __( 'Option 1', 'kirki' ),
        'option2' => __( 'Option 2', 'kirki' ),
        'option3' => __( 'Option 3', 'kirki' ),
        'option4' => __( 'Option 4', 'kirki' ),
        'option5' => __( 'Option 5', 'kirki' ),
        'option6' => __( 'Option 6', 'kirki' ),
    ),
);
?>
```

documentation pending

<small>Please keep in mind that you should always use WordPress's i18n functions for your labels and descriptions so they are translatable. More information on WordPress's i18n functions can be found on the [WordPress Codex](https://codex.wordpress.org/I18n_for_WordPress_Developers).

More information and details about the other arguments of this field can be found on the [Field Arguments](#field-arguments) section of these docs.</small>

## Number Field

```php
<?php
$controls[] = array(
    'type'        => 'number',
    'setting'     => 'number_demo',
    'label'       => __( 'This is the label', 'kirki' ),
    'description' => __( 'This is the control description', 'kirki' ),
    'help'        => __( 'This is some extra help. You can use this to add some additional instructions for users. The main description should go in the "description" of the field, this is only to be used for help tips.', 'kirki' ),
    'section'     => 'number_section',
    'default'     => '42',
    'priority'    => 10,
);
?>
```

documentation pending

<small>Please keep in mind that you should always use WordPress's i18n functions for your labels and descriptions so they are translatable. More information on WordPress's i18n functions can be found on the [WordPress Codex](https://codex.wordpress.org/I18n_for_WordPress_Developers).

More information and details about the other arguments of this field can be found on the [Field Arguments](#field-arguments) section of these docs.</small>

## Custom Field

```php
<?php
$controls[] = array(
    'type'        => 'custom',
    'setting'     => 'custom_demo',
    'label'       => __( 'This is the label', 'kirki' ),
    'description' => __( 'This is the control description', 'kirki' ),
    'help'        => __( 'This is some extra help. You can use this to add some additional instructions for users. The main description should go in the "description" of the field, this is only to be used for help tips.', 'kirki' ),
    'section'     => 'custom_section',
    'default'     => '<div style="padding: 30px;background-color: #333; color: #fff; border-radius: 50px;">You can enter custom markup in this control and use it however you want</div>',
    'priority'    => 10,
);
?>
```
documentation pending

<small>Please keep in mind that you should always use WordPress's i18n functions for your labels and descriptions so they are translatable. More information on WordPress's i18n functions can be found on the [WordPress Codex](https://codex.wordpress.org/I18n_for_WordPress_Developers).

More information and details about the other arguments of this field can be found on the [Field Arguments](#field-arguments) section of these docs.</small>

## Palette Field

```php
<?php
$controls[] = array(
    'type'        => 'palette',
    'setting'     => 'palette_demo',
    'label'       => __( 'This is the label', 'kirki' ),
    'description' => __( 'This is the control description', 'kirki' ),
    'help'        => __( 'This is some extra help. You can use this to add some additional instructions for users. The main description should go in the "description" of the field, this is only to be used for help tips.', 'kirki' ),
    'section'     => 'palette_section',
    'default'     => 'red',
    'priority'    => 10,
    'choices'     => array(
        'red' => array(
            '#ef9a9a',
            '#f44336',
            '#ff1744',
        ),
        'pink' => array(
            '#fce4ec',
            '#f06292',
            '#e91e63',
            '#ad1457',
            '#f50057',
        ),
        'cyan' => array(
            '#e0f7fa',
            '#80deea',
            '#26c6da',
            '#0097a7',
            '#00e5ff',
        ),
    ),
);
?>
```
documentation pending

<small>Please keep in mind that you should always use WordPress's i18n functions for your labels and descriptions so they are translatable. More information on WordPress's i18n functions can be found on the [WordPress Codex](https://codex.wordpress.org/I18n_for_WordPress_Developers).

More information and details about the other arguments of this field can be found on the [Field Arguments](#field-arguments) section of these docs.</small>

## Editor Field

```php
<?php
$controls[] = array(
    'type'        => 'editor',
    'setting'     => 'wysiwyg',
    'label'       => __( 'This is the label', 'kirki' ),
    'description' => __( 'This is the control description', 'kirki' ),
    'help'        => __( 'This is some extra help. You can use this to add some additional instructions for users. The main description should go in the "description" of the field, this is only to be used for help tips.', 'kirki' ),
    'default'     => '',
    'section'     => 'textarea_section',
);
?>
```

documentation pending

### Known Issues:

* There can only be 1 `'editor'` field. If more are added then you may see duplicate toolbars for them.