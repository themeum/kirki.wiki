There are 3 ways you can choose to store your data:

1. Using `theme_mods`
2. Using a separate `option` for each field
3. Using a serialized array and saving all fields using a single `option`.

Depending on the number of options your project will provide you can choose the appropriate method for handling your data.

If your project only provides a handful of options then you can choose pretty much any of the above options.

`theme_mods` are saved on a per-theme basis. So if for example you're building a theme and you want to allow each child theme to have its own set of options, then you might want to consider using theme_mods and not options.

`options` are not tied to specific theme, so if you want to make your settings persistent no matter which theme is activated then this is the way to go. When using options, you can also choose to save each option as a different row in the database, or save them all under a single option, in which case your options will be saved as a serialized array.

In case you have a lot of options then the recommended method is to use `theme_mods` for performance reasons.

You can see the difference in performance by conducting a simple experiment:

### Creating 1000 controls in the customizer using serialized options

```php
function my_customizer_test( $wp_customize ) {
	for ( $i = 1; $i <= 1000; $i++ ) {
		$wp_customize->add_setting( 'custom_settings[test_' . $i . ']', array(
			'default'           => 'default: ' . $i ,
			'sanitize_callback' => 'esc_attr',
			'transport'         => 'refresh',
			'type'              => 'option',
			'capability'        => 'edit_theme_options',
		) );
		$wp_customize->add_control( 'custom_settings[test_' . $i . ']', array(
			'label'    => 'setting #' . $i,
			'section'  => 'colors',
			'type'     => 'text',
			'priority' => $i,
			'settings' => 'custom_settings[test_' . $i . ']',
		) );
	}
}
add_action( 'customize_register', 'my_customizer_test' );
```

### Creating 1000 controls in the customizer using a separate option for each control

```php
function my_customizer_test( $wp_customize ) {
	for ( $i = 1; $i <= 1000; $i++ ) {
		$wp_customize->add_setting( 'custom_settings_test_' . $i, array(
			'default'           => 'default: ' . $i ,
			'sanitize_callback' => 'esc_attr',
			'transport'         => 'refresh',
			'type'              => 'option',
			'capability'        => 'edit_theme_options',
		) );
		$wp_customize->add_control( 'custom_settings_test_' . $i, array(
			'label'    => 'setting #' . $i,
			'section'  => 'colors',
			'type'     => 'text',
			'priority' => $i,
			'settings' => 'custom_settings_test_' . $i,
		) );
	}
}
add_action( 'customize_register', 'my_customizer_test', 11 );
```

### Creating 1000 controls in the customizer using theme_mods

```php
function my_customizer_test( $wp_customize ) {
	for ( $i = 1; $i <= 1000; $i++ ) {
		$wp_customize->add_setting( 'custom_settings_test_' . $i, array(
			'default'           => 'default: ' . $i ,
			'sanitize_callback' => 'esc_attr',
			'transport'         => 'refresh',
			'type'              => 'theme_mod',
			'capability'        => 'edit_theme_options',
		) );
		$wp_customize->add_control( 'custom_settings_test_' . $i, array(
			'label'    => 'setting #' . $i,
			'section'  => 'colors',
			'type'     => 'text',
			'priority' => $i,
			'settings' => 'custom_settings_test_' . $i,
		) );
	}
}
add_action( 'customize_register', 'my_customizer_test' );
```

Using the code snippets above you can create 1000 simple text controls. These will be added to the `colors` section of your theme (the twentyfifteen theme for example can be used for these tests).

If you use the code snippet that creates 1000 serialized options, you'll notice that the customizer is lagging and the performance suffers a lot.

If you use the code snippet that creates 1000 separate options in the db you'll notice that the customizer is pretty fast, but in that case you're basically creating 1000 new rows in the `wp_options` table which again is not ideal.

If you use the code snippet that creates 1000 controls using `theme_mods` you'll notice that the performance is pretty close to what you're getting when using a single option for each field. Granted, it's not as good, but the difference is barely noticeable. Though `theme_mods` are nothing more than a wrapper for serialized options with a couple more filters added, WP Core does an excellent job of handling them and pre-loading them so their performance is pretty great.
