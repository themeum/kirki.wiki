![Kirki Toolkit Documentation](https://cloud.githubusercontent.com/assets/588688/10711934/9fe82206-7a93-11e5-8c6b-60e23a031c68.png)

WordPress Core already allows you to create select controls.
Kirki extends those and uses [selectize.js](http://brianreavis.github.io/selectize.js/) on **all** select controls created by Kirki.

## Creating a select control

![select-control](https://cloud.githubusercontent.com/assets/588688/10713124/95122e6e-7ab9-11e5-9023-daad2c334112.jpeg)

```php
Kirki::add_field( '', array(
    'type'        => 'select',
    'settings'    => 'select_demo',
    'label'       => __( 'This is the label', 'kirki' ),
    'description' => __( 'This is the control description', 'kirki' ),
    'help'        => __( 'This is some extra help text.', 'kirki' ),
    'section'     => 'my_section',
    'default'     => 'option-1',
    'priority'    => 10,
    'choices'     => array(
        'option-1' => __( 'Option 1', 'kirki' ),
        'option-2' => __( 'Option 2', 'kirki' ),
        'option-3' => __( 'Option 3', 'kirki' ),
        'option-4' => __( 'Option 4', 'kirki' ),
    ),
) );
```
Select controls save their values as a string. You can define the options that will be available as an array using a `key => label` format, and the value that will be saved is the key.

## Creating multi-select controls

In case you want to allow your users to select multiple values simultaneously, you can do it by adding the `multiple` argument to your control:

![multi-select-control](https://cloud.githubusercontent.com/assets/588688/10713123/95104ab8-7ab9-11e5-8e5a-22956006193d.jpeg)

```php
Kirki::add_field( '', array(
    'type'        => 'select',
    'settings'    => 'select_demo',
    'label'       => __( 'This is the label', 'kirki' ),
    'description' => __( 'This is the control description', 'kirki' ),
    'help'        => __( 'This is some extra help text.', 'kirki' ),
    'section'     => 'my_section',
    'default'     => 'option-1',
    'priority'    => 10,
    'choices'     => array(
        'option-1' => __( 'Option 1', 'kirki' ),
        'option-2' => __( 'Option 2', 'kirki' ),
        'option-3' => __( 'Option 3', 'kirki' ),
        'option-4' => __( 'Option 4', 'kirki' ),
    ),
    'multiple'    => 3,
) );
```
The `multiple` argument can be any integer value and specifies how many values the user will be able to select simultaneously. In the example above the users will only be able to select up to 3 values from the array of values we define in our `choices`.

Also worth mentioning is that users are able to drag-n-drop the selected options and rearrange their order for maximum flexibility.

Values as saved as an `array` of keys.