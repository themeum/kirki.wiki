![Kirki Toolkit Documentation](https://cloud.githubusercontent.com/assets/588688/10711934/9fe82206-7a93-11e5-8c6b-60e23a031c68.png)

Text controls include:
* text
* textarea
* editor
* code

## Creating a `text` control

`text` controls allow you to add a simple, single-line text input.

![text-control](https://cloud.githubusercontent.com/assets/588688/10715504/65fed204-7b21-11e5-8551-2ec20f684d11.jpeg)

```php
Kirki::add_field( 'kirki_demo', array(
    'type'        => 'text',
    'settings'    => 'text_demo',
    'label'       => __( 'Text Control', 'kirki-demo' ),
    'help'        => __( 'This is a tooltip', 'kirki-demo' ),
    'default'     => __( 'This text is entered in the "text" control.', 'kirki-demo' ),
    'section'     => 'text',
    'default'     => '',
    'priority'    => 10,
) );
```

## Creating a `textarea` control

`textarea` controls are very similar to `text` controls. Their difference is that instead of a single-line input, you now have a textarea where users can enter significantly more data in multiple lines.

![textarea-control](https://cloud.githubusercontent.com/assets/588688/10715503/65f864dc-7b21-11e5-99fd-19aa71bc5d66.jpeg)

```php
Kirki::add_field( 'kirki_demo', array(
    'type'        => 'textarea',
    'settings'    => 'textarea_demo',
    'label'       => __( 'Textarea Control', 'kirki-demo' ),
    'help'        => __( 'This is a tooltip', 'kirki-demo' ),
    'default'     => __( 'This text is entered in the "textarea" control.', 'kirki-demo' ),
    'section'     => 'text',
    'default'     => '',
    'priority'    => 10,
) );
```

## Creating an `editor` control

`editor` controls allow you to use a WYSIWYG editor in the customizer. Similar to a `textarea` control, they simply add a toolbar to make HTML editing easier.

![editor-control](https://cloud.githubusercontent.com/assets/588688/10715502/65f5a68e-7b21-11e5-8dfe-f4083dc7fddd.jpeg)

```php
Kirki::add_field( 'kirki_demo', array(
    'type'        => 'editor',
    'settings'    => 'editor_demo',
    'label'       => __( 'Editor Control', 'kirki-demo' ),
    'help'        => __( 'This is a tooltip', 'kirki-demo' ),
    'section'     => 'text',
    'default'     => __( 'This text is entered in the "editor" control.', 'kirki-demo' ),
    'priority'    => 10,
) );
```
### Editor Control Known issues:

* There can only be 1 `'editor'` field. If more are added then you may see duplicate toolbars for them.

## Creating a `code` control

`code` controls use the [CodeMirror](https://codemirror.net/) script to properly format the code area.

You can define the language you'll be using (`css`, `html`, `javascript` etc) as well as the theme in the `choices` argument as seen in the code example below.

You can see a list of all available languages [here](https://codemirror.net/mode/index.html) and a list of all available themes [here](https://codemirror.net/demo/theme.html).

![code-control](https://cloud.githubusercontent.com/assets/588688/10715501/65f0e7de-7b21-11e5-8e1c-5f35bed10e74.jpeg)

```php
Kirki::add_field( 'kirki_demo', array(
    'type'        => 'code',
    'settings'    => 'code_demo',
    'label'       => __( 'Code Control', 'kirki' ),
    'help'        => __( 'This is a tooltip', 'kirki-demo' ),
    'description' => __( 'This is a simple code control. You can define the language you want as well as the theme. In this demo we are using a CSS editor with the monokai theme.', 'kirki-demo' ),
    'section'     => 'text',
    'default'     => 'body { background: #fff; }',
    'priority'    => 10,
    'choices'     => array(
        'language' => 'css',
        'theme'    => 'monokai',
        'height'   => 250,
    ),
) );
```
