![Kirki Toolkit Documentation](https://raw.githubusercontent.com/aristath/kirki-docs/gh-pages/img/kirki-documentation.png)

```php
<?php
$controls[] = array(
	'type'     => 'text',
	'settings'  => 'my_setting',
	'label'    => __( 'My custom control' ),
	'section'  => 'my_section',
	'default'  => 'some-default-value',
	'priority' => 1,
);
?>
```
Using the `type` argument you can define what type of control you want to add.
Kirki supports the following control types:

* radio
* checkbox
* color
* dropdown-pages
* image
* select
* text
* textarea
* upload
* radio-image
* radio-buttonset
* background
* multicheck
* slider
* switch
* toggle
* sortable
* number
