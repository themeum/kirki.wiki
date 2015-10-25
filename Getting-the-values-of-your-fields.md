![Kirki Toolkit Documentation](https://cloud.githubusercontent.com/assets/588688/10711934/9fe82206-7a93-11e5-8c6b-60e23a031c68.png)

To get the value of any of your settings we recommend using the WordPress core functions [`get_option`](https://codex.wordpress.org/Function_Reference/get_option) and [`get_theme_mod`](https://codex.wordpress.org/Function_Reference/get_theme_mod)

When using **Theme Mods**
```php
$value = get_theme_mod( 'option_name', 'default_value' );
```

When using **Options**
```php
$value = get_option( 'option_name', 'default_value' );
```

When using **Serialized Options**
```php
$options = get_option( 'option_name', array() );
$value   = ( isset( $options['setting_id'] ) ) ? $options['setting_id'] : 'default_value';
```