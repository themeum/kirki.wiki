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