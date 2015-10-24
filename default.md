![Kirki Toolkit Documentation](https://cloud.githubusercontent.com/assets/588688/10711934/9fe82206-7a93-11e5-8c6b-60e23a031c68.png)

You can use the `default` argument to set the default value for your settings.

Depending on the typo of control we're using this can be an integer, float, string, or even an array.

## radio
(string)

##checkbox
(boolean)

## color
(string)
In color controls we can define the color value as a hex (example: `#0088CC`) or as an rgba value (example: `rgba(100,20,12,0.4)`)
If we define the default value as an rgba color, then the control will have an alpha channel as well (opacity).

## dropdown-pages
(int/string)
numeric value of the page ID 

## image
(string)
URL to the image

## select
(string)

## text
(string)

## textarea
(string)

## upload
(string)

## radio-image
(string)

## radio-buttonset
(string)

## background
(array)
The default value for background controls is an array containing the following items:

#### `color`

(string) hex or rgba of the color we want to use. If an rgba value is used then the color-
alpha field will be used and if a hex value is used as default then a color field will be used instead.
`image`: (string), URL of the file we want to use for background. Leave empty if you don’t want to set a default image.

#### `repeat`

(string) can be one of the following:

* no-repeat
* repeat
* repeat-x
* repeat-y
* inherit.

Leave empty if you don't want your background control to include repeat.

#### `size`

(string) can be one of the following:

* inherit
* cover
* contain

#### `attach`

(string) can be one of the following:

* inherit
* fixed
* scroll

#### `position`

(string) can be one of the following:

* left-top
* left-center
* left-bottom
* right-top
* right-center
* right-bottom
* center-top
* center-center
* center-bottom

#### `opacity`

(integer) any number from `0` to `100`. `0` is completely opaque, `100` is solid.

CAUTION: If you don’t need to include all the controls for a background, then you can simply removing the default value for that property. Once you do, the corresponding control will be completely removed.

## multicheck
(array)
This is an array of strings.

## slider
(integer/float)

## switch
(boolean)

## toggle
(boolean)

## sortable
(array)
This is an array of strings.

## number
(int/string)
numeric value