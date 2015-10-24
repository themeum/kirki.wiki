![Kirki Toolkit Documentation](https://cloud.githubusercontent.com/assets/588688/10711934/9fe82206-7a93-11e5-8c6b-60e23a031c68.png)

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

## get_rgba

```php
Kirki_Color::get_rgba( $color, $opacity );
```

* `$color` (string): can be any hex color.  
* `$opacity` (float): a number from 0-100 

Converts a hex color to rgba.

Returns string of the rgba color, ready to use in your CSS.

**Note**: If the opacity used is between 0 and 1, it will be converted to a value between 1 and 100.
So If you use an opacity of 0.7, it will be translated to a 70% opacity, exactly the same as an opacity with a value of 70.

## get_brightness

```php
Kirki_Color::get_brightness( $color );
```

* `$color` (string): can be any hex color.

Returns float: a value between 0 and 255 (white has a brightness of 255, black has a brightness of 0)

## adjust_brightness

```php
Kirki_Color::adjust_brightness( $color, $steps );
```

* `$color` (string): can be any hex color.
* `$steps` (integer): a value between -255 (darken) and 255 (lighten)

Returns string: the sanitized hex color after the darken/lighten calculations have been applied.

## mix_colors

```php
Kirki_Color::mix_colors( $color1, $color2, $percentage );
```

* `$color1` (string) a hex color
* `$color2` (string) a hex color
* `$percentage` (float) a value between 0 and 100. It represents the percent of the first color to be used it the mix. default is 50 (equal mix)

Returns string: the sanitized hex color after the color mixing calculations.