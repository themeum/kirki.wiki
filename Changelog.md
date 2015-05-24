![Kirki Toolkit Documentation](https://raw.githubusercontent.com/aristath/kirki-docs/gh-pages/img/kirki-documentation.png)

**0.8.4**<br>
_April 6, 2014, dev time: 0.5 hours_

* Fix: Color sanitization was distorting 0 characters in the color hex.
* Fix: Properly sanitizing ColorAlpha controls
* Fix: Sanitizing more properties in the Fields class
* Fix: removing remnant double-sanitization calls from the controls classes

**0.8.3**<br>
_April 5, 2014, dev time: 28 hours_

* New: Introduce a Field class
* New: Introduce a Builder class
* Tweak: Code Cleanups
* New: Added ability to use 'option' as the setting type
* Fix : Bugs in the color calculation class
* Tweak: Everything gets sanitized in the "Field" class
* Fix: Bugs in sortable field
* Fix: Editor control had no description
* New: Added a color-alpha control. To use it just set an rgba color as the default value.
* Tweak: SCSS & CSS improvements
* Fix: Various PHP notices and warnings when no fields are defined
* Tweak: More efficient color sanitization method
* Tweak: Improved number control presentation
* Tweak: Improved the way background fields are handled
* Tweak: Checkboxes styling
* New: Allow using rgba values for background colors
* Fix: CSS fix - :focus color for active section
* New: Add a static 'prepare' method to the ScriptRegistry class
* Fix: Issues with the URL when Kirki is embedded in a theme

**0.8.2**<br>
_March 30, 2015, dev time: 5 minutes_

* Fix: Autoloader could not properly include files due to strtolower()

**0.8.1**<br>
_March 30, 2015, dev time: 30 minutes_

* Fix: Translation strings now overridable using the config filter.

**0.8.0**<br>
_March 30, 2015, dev time: 32 hours_

* Improvement: OOP redesign (props @vpratfr)
* New: Added Palette control
* New: Added Editor control (WYSIWYG - uses TinyMCE)
* New: Added Custom control (free html)
* New: Added a Kirki_Colourlovers class to use palettes from the colourlovers API
* New: Added a composer file (props @vpratfr)
* Fix: Wrong settings IDs
* Fix: Color calculation on RGBA functions were off
* Tweak: Restructuring the plugin (props @vpratfr)
* New: added a functional kirki_get_option() function
* Tweak: Simplified configuration options.
* New: Turn Kirki into a singleton and a facade (props @vpratfr)
* Tweak: Completely re-written the customizer styles
* New: Using SASS for customizer styles
* Tweak: Deprecating the group_title control in favor of the new custom control
* Tweak: Changed the CSS for checkboxes

**0.7.1**<br>
_March 15, 2015, dev time: 2 hours_

* Removed: Remove the `kirki_get_option` function that was introduced in 0.7 as it's not working properly yet.
* Fix: Undefined index notice when a default value for the control was not defined
* Tweak: `logo_image` now injects an `img` element instead of a `div` with custom background
* New: Added `description` argument in the kirki configuration (replaces the theme description)

**0.7**<br>
_March 14, 2015, dev time: 10 hours_

* Fix: Array to string conversion that happened conditionally when used with googlefonts. (props @groucho75)
* Fix: Background opacity affects background-position of bg image
* Fix: font-weight not being applied on google fonts
* New: Added `kirki_get_option( $setting );` function that also gets default values
* Tweak: Singleton for main plugin class
* Fix: Prevent empty help tooltips
* New: Added `toggle` control
* New: Added `switch` control
* Fix: Color controls were not being reset to default:
* Tweak: Tooltips now loaded via jQuery
* Tweak: Renamed `setting` to settings for consistency with WordPress core
* Tweak: Renamed `description` to `help` and `subtitle` to `description for consistency with WordPress core
* Tweak: Backwards-compatibility improvements
* New: Allow hiding background control elements by not including default values for them
* Tweak: Performance improvements
* Tweak: Using WordPress core controls instead of custom ones when those are available
* Tweak: Separate logic for multiple-type controls that were using the "mode" argument. This has been deprecated in favor of completely separate control types.

**0.6.2**<br>
_March 2, 2015, dev time: 3 hours_

* Fix: Frontend styles were not properly enqueued (props @dmgawel)
* New: Allow multiple output styles per control defined as an array of arrays.
* Fix: Background control styles
* Fix: Serialise default values for the sortable control. Now you can define default values as an array.
* Fix: Required script
* Fix: \'_opacity\' was added to a lot of controls by mistake. Removed it and wrote a migration script.

**0.6.1**<br>
_February 25, 2015, dev time: 1 hours_

* Fix: Sortables controls had a JS conflict
* Fix: Switches & Toggles were not properly working

**0.6.0**<br>
_February 25, 2015, dev time: 9 hours_

* Fix: Tooltips now properly working
* New: Added checkbox switches
* New: Added checkbox toggles
* Fix: Generated CSS is not properly combined & minified
* Fix: Re-structuring files hierarchy
* Fix: Simplify the way controls are loaded
* New: Only load control classes when they are needed
* New: Introducing Kirki_Customize_Control class
* Fix: CSS tweaks
* New: Sortable control (creating one is identical to a select control, but with `\'type\' => \'sortable\'`)
* Fix: Double output CSS (props @agusmu)
* New: Google fonts now parsed from a json file.

**0.5.1**<br>
_January 22, 2015_

* Fix: Transport defaults to refresh instead of postMessage
* Fix: undefined index notice.

**0.5**<br>
_January 21, 2015_

* New: Automatic output of styles for generic controls.
* New: Automatic output of styles + scripts for fonts (including googlefonts )
* New: The \'output\' argument on background controls is now an array for consistency with other controls. Older syntax is still compatible though. :)
* New: Add the ability to auto-generate styles for colors.
* Fix: Add a blank stylesheet if we need one and no stylesheet_id has been defined in the config options.
* Fix: CSS-only tooltips. Fixes issue with tooltips now showing up on WP >= 4.1
* Fix: Code cleanups
* New: Added support for WordPress\'s transport arguments
* Fix: All controls now have a sanitization callback. Users can override the default sanitizations by adding their own \'sanitize_callback\' argument.
* Fix: OOP rewrite
* Fix: Strip protocol from Google API link
* Fix: Loading order for some files
* Fix: Removed deprecated less_var argument

**0.4**<br>
_October 25, 2014_

* Fix: bugfix for selector
* New: Change the Kirki theme based on which admin theme is selected.
* Fix: Tranlsation domain issue
* New: Added a \"group_title\" control
* Fix: Updated the required script
* Fix: Updating CSS
* Other minor improvements and bugfixes

**0.3**<br>
_May 26, 2014_

* new: added background field
* new: added \'output\' argument to directly output the CSS

**0.2**<br>
_May 9, 2014_

* Initial version