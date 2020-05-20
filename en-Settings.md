Language: [[en|en Settings]], [[de|de Einstellungen]]

Characteristic: _Statify_ comes without an ordinary option page. Plugin settings can be adjusted directly in the _Statify_ widget using the "Configure" link. _Statify_ has the link "Settings" in the overview with installed plugins which serves as a jump to the plugin options.

### Period of data saving
_Statify_ keeps statistics data only for a restricted number of days: 2 weeks are set as default, time intervals up to one year are available as an option.

By default, the statistics plugin records 2 weeks. Entries of older dates are deleted in favor of database size. For this purpose, a daily cronjob checks the age of the data stock and acts when required.

### Number of entries in top lists
Amount of links to be displayed in the best list (_Top referers_, _Top targets_).
_3_ as the default value.

### Entries in top lists only for today 
The selectable option added in _Statify 0.8_ reduces the display of entries in _Bestlists_ to the current day. Important: The stored records of the previous days do not get lost.

In the active state the function provides a quick overview of the top placements of today. Switched off (default) the plugin lists the best values of the whole time period.


### Page tracking via JavaScript
If a caching plugin such as [Cachify](http://cachify.de) is installed in the WordPress blog, _Statify_ can not correctly log the page calls (possibly) because blog pages are sent directly from the plugin cache and _Statify_ is bypassed.

_Statify 1.1_ is equipped with optional JavaScript tracking: A prepared JavaScript snippet is injected itself into each blog page and records page views in expected form.

For the correct approach of the function, the template _footer.php_ must have the function call [`wp_footer()`](https://developer.wordpress.org/reference/functions/wp_footer/) (depending on the WordPress theme used).

***

# Jumping marks
 * [[Settings|en Settings]]
 * [[Notes|en Notes]]
 * [[Hooks|en Hooks]]
 * [[Installation|en Installation]]
 * [[FAQ|en FAQ]]
 * [[Donate|en Donate]]
 * [[Changelog|en Changelog]]