![Kirki Toolkit Documentation](https://raw.githubusercontent.com/aristath/kirki-docs/gh-pages/img/kirki-documentation.png)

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