When you create a new field using the Kirki API, we automatically create the setting and the control for that field.

Below is a list of all the arguments you can use when creating a field as well as documentation on each of these arguments.

## Breakdown of a field creation call:

When creating fields you will have to use a syntax like this:

```php
Kirki::add_field( $config_id, $field_arguments )
```

* `$config_id`: string. See [Getting Started - Creating a configuration](https://github.com/aristath/kirki/wiki/Getting-Started#creating-a-configuration-for-your-project) for details. You can use the configuration to define how your project will save & handle data.
* `$field_arguments`: array. This is where you can define the properties of your field. Read below for a detailed breakdown of each argument.