```php
Kirki::add_config( $id, $args );
```
Kirki allows you to create configurations for your plugins or themes and group them by an `id`.
All fields that are then linked to that ID will inherit the configuration properties.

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