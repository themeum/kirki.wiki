![Kirki Toolkit Documentation](https://cloud.githubusercontent.com/assets/588688/10711934/9fe82206-7a93-11e5-8c6b-60e23a031c68.png)

We take security seriously and we have multiple checks throughout the code.

All fields in the customizer have a `sanitize_callback` defined by default, no matter if you specify it or not. Of course if you specify your own `sanitize_callback` in a field your selection will override the default callback, so you're still free to do whatever you wish, but for security reasons if you don't include one we will use one of our own instead, based on the field type.

You can find the default sanitization filters we apply in the [fallback_callback](https://github.com/reduxframework/kirki/blob/master/includes/class-kirki-fields.php#L565-L634) method, and the [Kirki_Sanitize](https://github.com/reduxframework/kirki/blob/master/includes/class-kirki-sanitize.php) class.

All titles, descriptions etc in your fields are also sanitized before being displayed.

When you're using the [[output]] argument in your fields, the CSS is also sanitized before being output to the `<head>` of your document.

When you're in the customizer if you're using the [[js_vars]] to have some `js` auto-generated for your `postMessage` controls everything is also checked for validity.

If there is something that will be displayed to you or your users, you can be sure it has been sanitized.

The only exception is the `custom` control. The purpose of that control is to allow developers to output raw HTML and should be used with caution. When you're creating a custom control please write your own custom sanitization functions.