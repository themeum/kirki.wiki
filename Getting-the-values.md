To get the value of any of your settings you can use either the WordPress core functions [`get_option`](https://codex.wordpress.org/Function_Reference/get_option) and [`get_theme_mod`](https://codex.wordpress.org/Function_Reference/get_theme_mod), or the kirki-specific function `kirki_get_option`.

Usage: 
```php
$value = kirki_get_option( $option_id );
```

Benefits of using the `kirki_get_option` function:
* It works no matter if you're using theme_mods or options
* If the option_id you're looking for is part of an array, it will automatically get the value
* You don't have to define a default value as it's automatically retrieved from the API.