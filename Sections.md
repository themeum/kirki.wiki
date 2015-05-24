![Kirki Toolkit Documentation](https://raw.githubusercontent.com/aristath/kirki-docs/gh-pages/img/kirki-documentation.png)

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