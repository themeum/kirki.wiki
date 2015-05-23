## Multicheck Field

```php
<?php
$controls[] = array(
    'type'        => 'multicheck',
    'setting'     => 'multicheck_demo',
    'label'       => __( 'This is the label', 'kirki' ),
    'description' => __( 'This is the control description', 'kirki' ),
    'help'        => __( 'This is some extra help. You can use this to add some additional instructions for users. The main description should go in the "description" of the field, this is only to be used for help tips.', 'kirki' ),
    'section'     => 'multicheck_section',
    'default'     => array(
        'option-1',
        'option-2'
    ),
    'priority'    => 10,
    'choices'     => array(
        'option-1' => __( 'Option 1', 'kirki' ),
        'option-2' => __( 'Option 2', 'kirki' ),
        'option-3' => __( 'Option 3', 'kirki' ),
        'option-4' => __( 'Option 4', 'kirki' ),
    ),
);
?>
```

documentation pending

<small>Please keep in mind that you should always use WordPress's i18n functions for your labels and descriptions so they are translatable. More information on WordPress's i18n functions can be found on the [WordPress Codex](https://codex.wordpress.org/I18n_for_WordPress_Developers).

More information and details about the other arguments of this field can be found on the [Field Arguments](#field-arguments) section of these docs.</small>

## Slider Field

```php
<?php
$controls[] = array(
    'type'        => 'slider',
    'setting'     => 'slider_demo',
    'label'       => __( 'This is the label', 'kirki' ),
    'description' => __( 'This is the control description', 'kirki' ),
    'help'        => __( 'This is some extra help. You can use this to add some additional instructions for users. The main description should go in the "description" of the field, this is only to be used for help tips.', 'kirki' ),
    'section'     => 'slider_section',
    'default'     => 20,
    'priority'    => 10,
    'choices'     => array(
        'min'  => -100,
        'max'  => 100,
        'step' => 10
    ),
);
?>
```
documentation pending

<small>Please keep in mind that you should always use WordPress's i18n functions for your labels and descriptions so they are translatable. More information on WordPress's i18n functions can be found on the [WordPress Codex](https://codex.wordpress.org/I18n_for_WordPress_Developers).

More information and details about the other arguments of this field can be found on the [Field Arguments](#field-arguments) section of these docs.</small>

## Switch Field

```php
<?php
$controls[] = array(
    'type'        => 'switch',
    'setting'     => 'switch_demo',
    'label'       => __( 'This is the label', 'kirki' ),
    'description' => __( 'This is the control description', 'kirki' ),
    'help'        => __( 'This is some extra help. You can use this to add some additional instructions for users. The main description should go in the "description" of the field, this is only to be used for help tips.', 'kirki' ),
    'section'     => 'switch_section',
    'default'     => 0,
    'priority'    => 10,
);
?>
```

documentation pending

<small>Please keep in mind that you should always use WordPress's i18n functions for your labels and descriptions so they are translatable. More information on WordPress's i18n functions can be found on the [WordPress Codex](https://codex.wordpress.org/I18n_for_WordPress_Developers).

More information and details about the other arguments of this field can be found on the [Field Arguments](#field-arguments) section of these docs.</small>

## Toggle Field

```php
<?php
$controls[] = array(
    'type'        => 'switch',
    'setting'     => 'switch_demo_2',
    'label'       => __( 'This is the label', 'kirki' ),
    'description' => __( 'This is the control description', 'kirki' ),
    'help'        => __( 'This is some extra help. You can use this to add some additional instructions for users. The main description should go in the "description" of the field, this is only to be used for help tips.', 'kirki' ),
    'section'     => 'switch_section',
    'default'     => 1,
    'priority'    => 10,
);
?>
```
documentation pending

<small>Please keep in mind that you should always use WordPress's i18n functions for your labels and descriptions so they are translatable. More information on WordPress's i18n functions can be found on the [WordPress Codex](https://codex.wordpress.org/I18n_for_WordPress_Developers).

More information and details about the other arguments of this field can be found on the [Field Arguments](#field-arguments) section of these docs.</small>

## Sortable Field

```php
<?php
$controls[] = array(
    'type'        => 'sortable',
    'setting'     => 'sortable_demo',
    'label'       => __( 'This is the label', 'kirki' ),
    'description' => __( 'This is the control description', 'kirki' ),
    'help'        => __( 'This is some extra help. You can use this to add some additional instructions for users. The main description should go in the "description" of the field, this is only to be used for help tips.', 'kirki' ),
    'section'     => 'sortable_section',
    'default'     => array(
        'option3',
        'option1',
        'option4'
    ),
    'priority'    => 10,
    'choices'     => array(
        'option1' => __( 'Option 1', 'kirki' ),
        'option2' => __( 'Option 2', 'kirki' ),
        'option3' => __( 'Option 3', 'kirki' ),
        'option4' => __( 'Option 4', 'kirki' ),
        'option5' => __( 'Option 5', 'kirki' ),
        'option6' => __( 'Option 6', 'kirki' ),
    ),
);
?>
```

documentation pending

<small>Please keep in mind that you should always use WordPress's i18n functions for your labels and descriptions so they are translatable. More information on WordPress's i18n functions can be found on the [WordPress Codex](https://codex.wordpress.org/I18n_for_WordPress_Developers).

More information and details about the other arguments of this field can be found on the [Field Arguments](#field-arguments) section of these docs.</small>

## Number Field

```php
<?php
$controls[] = array(
    'type'        => 'number',
    'setting'     => 'number_demo',
    'label'       => __( 'This is the label', 'kirki' ),
    'description' => __( 'This is the control description', 'kirki' ),
    'help'        => __( 'This is some extra help. You can use this to add some additional instructions for users. The main description should go in the "description" of the field, this is only to be used for help tips.', 'kirki' ),
    'section'     => 'number_section',
    'default'     => '42',
    'priority'    => 10,
);
?>
```

documentation pending

<small>Please keep in mind that you should always use WordPress's i18n functions for your labels and descriptions so they are translatable. More information on WordPress's i18n functions can be found on the [WordPress Codex](https://codex.wordpress.org/I18n_for_WordPress_Developers).

More information and details about the other arguments of this field can be found on the [Field Arguments](#field-arguments) section of these docs.</small>

## Custom Field

```php
<?php
$controls[] = array(
    'type'        => 'custom',
    'setting'     => 'custom_demo',
    'label'       => __( 'This is the label', 'kirki' ),
    'description' => __( 'This is the control description', 'kirki' ),
    'help'        => __( 'This is some extra help. You can use this to add some additional instructions for users. The main description should go in the "description" of the field, this is only to be used for help tips.', 'kirki' ),
    'section'     => 'custom_section',
    'default'     => '<div style="padding: 30px;background-color: #333; color: #fff; border-radius: 50px;">You can enter custom markup in this control and use it however you want</div>',
    'priority'    => 10,
);
?>
```
documentation pending

<small>Please keep in mind that you should always use WordPress's i18n functions for your labels and descriptions so they are translatable. More information on WordPress's i18n functions can be found on the [WordPress Codex](https://codex.wordpress.org/I18n_for_WordPress_Developers).

More information and details about the other arguments of this field can be found on the [Field Arguments](#field-arguments) section of these docs.</small>

## Palette Field

```php
<?php
$controls[] = array(
    'type'        => 'palette',
    'setting'     => 'palette_demo',
    'label'       => __( 'This is the label', 'kirki' ),
    'description' => __( 'This is the control description', 'kirki' ),
    'help'        => __( 'This is some extra help. You can use this to add some additional instructions for users. The main description should go in the "description" of the field, this is only to be used for help tips.', 'kirki' ),
    'section'     => 'palette_section',
    'default'     => 'red',
    'priority'    => 10,
    'choices'     => array(
        'red' => array(
            '#ef9a9a',
            '#f44336',
            '#ff1744',
        ),
        'pink' => array(
            '#fce4ec',
            '#f06292',
            '#e91e63',
            '#ad1457',
            '#f50057',
        ),
        'cyan' => array(
            '#e0f7fa',
            '#80deea',
            '#26c6da',
            '#0097a7',
            '#00e5ff',
        ),
    ),
);
?>
```
documentation pending

<small>Please keep in mind that you should always use WordPress's i18n functions for your labels and descriptions so they are translatable. More information on WordPress's i18n functions can be found on the [WordPress Codex](https://codex.wordpress.org/I18n_for_WordPress_Developers).

More information and details about the other arguments of this field can be found on the [Field Arguments](#field-arguments) section of these docs.</small>

## Editor Field

```php
<?php
$controls[] = array(
    'type'        => 'editor',
    'setting'     => 'wysiwyg',
    'label'       => __( 'This is the label', 'kirki' ),
    'description' => __( 'This is the control description', 'kirki' ),
    'help'        => __( 'This is some extra help. You can use this to add some additional instructions for users. The main description should go in the "description" of the field, this is only to be used for help tips.', 'kirki' ),
    'default'     => '',
    'section'     => 'textarea_section',
);
?>
```

documentation pending

### Known Issues:

* There can only be 1 `'editor'` field. If more are added then you may see duplicate toolbars for them.