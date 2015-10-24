![Kirki Toolkit Documentation](https://cloud.githubusercontent.com/assets/588688/10711934/9fe82206-7a93-11e5-8c6b-60e23a031c68.png)

The Customizer in WordPress has a [WordPress Customizer API Reference](https://developer.wordpress.org/themes/advanced-topics/customizer-api/) that you should learn how to use.

Kirki is not a replacement for that API, nor is it something that should be used without prior knowledge of the core WordPress Customizer APIs.

## Getting familiar with the Customizer structure

The customizer has Panels, Sections and Controls.

When you create a field, a control is created for that field, and it is that control that allows users to edit the options you have in your theme.

To help properly organise the controls in the customizer, all fields *must* be assigned to a section. Optionally you can also create panels that will contain the sections you create.

## Creating Panels

Panels are wrappers for sections, a way to group multiple sections together.
There are 2 methods you can use to create a new Panel:

**1: Using the WordPress Customizer API:**

```php
add_action( 'customize_register', function( $wp_customize ) {
	$wp_customize->add_panel( 'panel_id', array(
        'priority'    => 10,
        'title'       => __( 'My Title', 'textdomain' ),
        'description' => __( 'My Description', 'textdomain' ),
    ) );
} );
```

**2: Using the Kirki API:**

```php
Kirki::add_panel( 'panel_id', array(
    'priority'    => 10,
    'title'       => __( 'My Title', 'textdomain' ),
    'description' => __( 'My Description', 'textdomain' ),
) );
```

The `Kirki::add_panel()` method is nothing more than a wrapper for the WordPress customizer API and therefore follows the exact same syntax. More information on WordPress Customizer Panels can be found on the [WordPress Codex](https://developer.wordpress.org/themes/advanced-topics/customizer-api/#panels)

## Creating Sections

Sections are wrappers for fields, a way to group multiple fields together.
All fields must belong to a section, no field can be an orphan.

There are 2 methods you can use to create a new Section:

**1: Using the WordPress Customizer API:**

```php
add_action( 'customize_register', function( $wp_customize ) {
	$wp_customize->add_section( 'custom_css', array(
	    'title'          => __( 'Custom CSS' ),
	    'description'    => __( 'Add custom CSS here' ),
	    'panel'          => '', // Not typically needed.
	    'priority'       => 160,
	    'capability'     => 'edit_theme_options',
	    'theme_supports' => '', // Rarely needed.
	) );
}
```

**2: Using the Kirki API:**

```php
Kirki::add_section( 'custom_css', array(
    'title'          => __( 'Custom CSS' ),
    'description'    => __( 'Add custom CSS here' ),
    'panel'          => '', // Not typically needed.
    'priority'       => 160,
    'capability'     => 'edit_theme_options',
    'theme_supports' => '', // Rarely needed.
) );
```

The `Kirki::add_section()` method is nothing more than a wrapper for the WordPress customizer API and therefore follows the exact same syntax. More information on WordPress Customizer Sections can be found on the [WordPress Codex](https://developer.wordpress.org/themes/advanced-topics/customizer-api/#sections)

## Creating a Configuration for your project

When you create a project using Kirki, first you have to register a configuration for that project.
This way, when you add a new field you can reference that configuration and your fields will inherit these congiguration's properties.

```php
Kirki::add_config( $config_id, $args );
```

Example:
```php
Kirki::add_config( 'my_theme', array(
	'capability'    => 'edit_theme_options',
	'option_type'   => 'option',
	'option_name'   => 'my_theme',
) );
```
* `capability`: any valid WordPress capability. See the [WordPress Codex](https://codex.wordpress.org/Roles_and_Capabilities) for details.
* `option_type`: can be either `option` or `theme_mod`.
* `option_name` : If you're using options instead of theme mods then you can use this to specify an option name. All your fields will then be saved as an array under that option in the WordPress database.

To create a field that will then use this configuration you can add your fields like this:
```php
Kirki::add_field( 'my_theme', $field_args );
```

## Adding Fields

If you are familiar with the WordPress Customizer API then this will be a lot easier for you.
To add a new simple text field using Kirki you will have to add the following to your project:

```php
Kirki::add_field( 'my_config', array(
	'settings' => 'my_setting',
	'label'    => __( 'My custom control', 'translation_domain' ),
	'section'  => 'my_section',
	'type'     => 'text',
	'priority' => 10,
	'default'  => 'some-default-value',
) );
```

This of course requires that you have first created a `'my_config'` configuration as documented on the [Creating a Configuration for your Project](#creating-a-configuration-for-your-project) section above.

What Kirki does internally would look something like this:
```php
function my_custom_text_settings( $wp_customize ) {

	// Register the settings
	$wp_customize->add_setting( 'my_setting', array(
		'default'        => 'some-default-value',
		'type'           => 'theme_mod',
		'capability'     => 'edit_theme_options',
	) );

	// Add the controls
	$wp_customize->add_control( 'my_setting', array(
		'label'       => __( 'My custom control', 'translation_domain' ),
		'section'     => 'my_section',
		'settings'    => 'my_setting',
		'type'        => 'text',
		'priority'    => 10
    ) );
}
add_action( 'customize_register', 'my_custom_text_settings' );
```
