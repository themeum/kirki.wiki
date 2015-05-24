![Kirki Toolkit Documentation](https://raw.githubusercontent.com/aristath/kirki-docs/gh-pages/img/kirki-documentation.png)

To get the value of any of your settings you can use either the WordPress core functions [`get_option`](https://codex.wordpress.org/Function_Reference/get_option) and [`get_theme_mod`](https://codex.wordpress.org/Function_Reference/get_theme_mod), or the kirki-specific `Kirki::get_option()` method.

Usage:
```php
$value = Kirki::get_option( $config_id, $option_id );
```

Benefits of using the `Kirki::get_option()` method:
* It works no matter if you're using theme_mods, serialized options or individual options.
* You don't have to define a default value as it's automatically retrieved from the API.
* Simple and consistent