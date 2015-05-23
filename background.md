## Background Field

```php
<?php
$fields[] = array(
    'type'        => 'background',
    'setting'     => 'background_demo',
    'label'       => __( 'This is the label', 'kirki' ),
    'description' => __( 'This is the control description', 'kirki' ),
    'help'        => __( 'This is some extra help. You can use this to add some additional instructions for users. The main description should go in the "description" of the field, this is only to be used for help tips.', 'kirki' ),
    'section'     => 'background_section',
    'default'     => array(
        'color'    => 'rgba(25,170,141,0.7)',
        'image'    => '',
        'repeat'   => 'no-repeat',
        'size'     => 'cover',
        'attach'   => 'fixed',
        'position' => 'left-top',
        'opacity'  => 100
    ),
    'priority'    => 10,
    'output'      => '.hentry',
);
?>
```

![animated image of a background field](/images/fields/background.gif)

The default value for background controls is an array:

* `color`: (string) hex or rgba of the color we want to use. If an rgba value is used then the [color-alpha](#color-alpha-field) field will be used and if a hex value is used as default then a [color](#colo-field) field will be used instead.
* `image`: (string), URL of the file we want to use for background. Leave empty if you don't want to set a default image.
* `repeat`: (string) can be one of the following:
	* `no-repeat`
	* `repeat`
	* `repeat-x`
	* `repeat-y`
	* `inherit`.
* `size`: (string) can be one of the following:
	* `inherit`
	* `cover`
	* `contain`
* `attach`: (string) can be one of the following:
	* `inherit`
	* `fixed`
	* `scroll`
* `position`: (string) can be one of the following:
	* `left-top`
	* `left-center`
	* `left-bottom`
	* `right-top`
	* `right-center`
	* `right-bottom`
	* `center-top`
	* `center-center`
	* `center-bottom`
* `opacity`: (integer) any number from 0 to 100. 0 is completely opaque, 100 is solid.

**CAUTION**: If you don't need to include all the controls for a background, then you can simply removing the default value for that property. Once you do, the corresponding control will be completely removed.

<small>Please keep in mind that you should always use WordPress's i18n functions for your labels and descriptions so they are translatable. More information on WordPress's i18n functions can be found on the [WordPress Codex](https://codex.wordpress.org/I18n_for_WordPress_Developers).

More information and details about the other arguments of this field can be found on the [Field Arguments](#field-arguments) section of these docs.</small>
