![Kirki Toolkit Documentation](https://raw.githubusercontent.com/aristath/kirki-docs/gh-pages/img/kirki-documentation.png)

![Kirki Toolkit](https://raw.githubusercontent.com/aristath/kirki-docs/gh-pages/img/banner-1544x500.png)
# MEET KIRKI: The WordPress Customizer Toolkit.

Kirki is **not a framework**.
It's a Toolkit allowing WordPress developers to use the Customizer and take advantage of its advanced features and flexibility by abstracting the code and making it easier for everyone to create beautiful and meaningful user experiences.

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