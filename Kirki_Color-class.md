## sanitize_hex

```php
Kirki_Color::sanitize_hex( $color, $hash );
```

`$color` can be any hex color.  
`$hash` (boolean) defaults to true. Whether we want the returned value prefixed with a `#` or not. If set to `false` then the sanitized hex is returned without `#`