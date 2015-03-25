## sanitize_hex

Sanitises the value of a hex color.

Returns string of the sanitized hex.

```php
Kirki_Color::sanitize_hex( $color, $hash );
```

* `$color`: can be any hex color.  
* `$hash`: (boolean) defaults to true. Whether we want the returned value prefixed with a `#` or not. If set to `false` then the sanitized hex is returned without `#`

## get_rgb

Converts a hex color to rgb.

Returns an `array` if `$implode` is set to `true` ( `array( $red, $green, $blue )` ).
Returns a `string` if `$implode` is set to `false`.

```php
Kirki_Color::get_rgb( $hex, $implode )
```

* `$hex`: The hex value of the color we want to convert to.
* `$implode`: (boolean) defaults to `false`.