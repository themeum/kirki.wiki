## sanitize_hex

```php
Kirki_Color::sanitize_hex( $color, $hash );
```

* `$color` (string): can be any hex color.  
* `$hash` (boolean): defaults to true. Whether we want the returned value prefixed with a `#` or not. If set to `false` then the sanitized hex is returned without `#`

Sanitises the value of a hex color.

Returns string of the sanitized hex.


## get_rgb

```php
Kirki_Color::get_rgb( $hex, $implode )
```
* `$hex` (string): The hex value of the color we want to convert to.
* `$implode` (boolean): defaults to `false`.

Converts a hex color to rgb.

Returns an `array` if `$implode` is set to `false` (default):
```php
array( $red, $green, $blue )
```
* Returns a `string` if `$implode` is set to `true`: `$red,$green,$blue`. Please note that if you want to use this value in your CSS you should do something like this:

```php
$rgb_color = 'rgb(' . Kirki_Color::get_rgb( '#fff', true ) . ')';
```
But we recommend you use the `get_rgba` method instead.