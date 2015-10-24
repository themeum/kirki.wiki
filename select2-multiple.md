![Kirki Toolkit Documentation](https://cloud.githubusercontent.com/assets/588688/10711934/9fe82206-7a93-11e5-8c6b-60e23a031c68.png)

![Checkbox Field](https://raw.githubusercontent.com/aristath/kirki-docs/df25821b601c44f475577d811fc6121996d1286b/img/select2-multiple.gif)

```php
Kirki::add_field( '', array(
    'type'        => 'select2-multiple',
    'settings'    => 'select_demo_2',
    'label'       => __( 'Select2', 'kirki' ),
    'description' => __( 'This is the control description', 'kirki' ),
    'help'        => __( 'This is some extra help. You can use this to add some additional instructions for users. The main description should go in the "description" of the field, this is only to be used for help tips.', 'kirki' ),
    'section'     => 'select2-multiple',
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

On Select2 Multiple fields, you can specify the options that will be available to your users by editing the `choices` argument and specifying an array of options in the form of `key => label`. By clicking the white space inside the select area, all options are being displayed, highlighting the chosen ones.

> Please keep in mind that you should always use WordPress's i18n functions for your labels and descriptions so they are translatable. More information on WordPress's i18n functions can be found on the [WordPress Codex](https://codex.wordpress.org/I18n_for_WordPress_Developers).