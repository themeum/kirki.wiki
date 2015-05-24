You can use Kirki to add configurations, fields, sections and panels to the customizer.
This does not replace the WordPress Customizer API, you can still use the default WordPress methods and we advise you to familiarize yourselves with it.
An excellent handbook for the WordPress Customizer can be found on the [developer.wordpress.org](https://developer.wordpress.org/themes/advanced-topics/customizer-api/) website.

Our API is simply a wrapper for the default WordPress methods, simplifying the syntax and allowing you to write more with less code and taking advantage of some of our most advanced features.

## Methods:

#### Configuration:
```php
Kirki::add_config()
```
See [[Configuration]] for more details.

#### Panels:
```php
Kirki::add_panel()
```
See [[Panels]] for more details.

#### Sections:
```php
Kirki::add_section()
```
See [[Sections]] for more details.

#### Fields:
```php
Kirki::add_field()
```
See [[Fields]] for more details.