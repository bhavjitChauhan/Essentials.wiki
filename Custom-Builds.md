Essentials is made up of four components.

![Essentials Component Structure](https://i.imgur.com/25Nirgf.png)

* **Essentials Core**
  * 16 functions: `attempt`, `chainAsync`, `clean`, `complement`, `generateUUID`, `getColonTime`, `inherit`, `isFont`, `isImage`, `isSound`, `mostPerformant`, `pop`, `printf`, `push`, `randomInt`, `timeTaken`
* **Color Essentials**
  * 140 variables, 6 functions: `hexToRGB`, `HSBToRGB`, `RGBToHex`, `RGBToHSB`, `toHSB`, `toRGB`
* **Text Essentials**
  * 17 functions: `font`, `formatDuration`, `highlightText`, `lightOrDarkText`, `multicoloredText`, `ordinalSuffix`, `outlineText`, `pluralize`, `String.prototype.format`, `String.prototype.obfuscate`, `String.prototype.removeNonASCII`, `String.prototype.toCamelCase`, `String.prototype.toKebabCase`, `String.prototype.toSnakeCase`, `String.prototype.toTitleCase`, `underlineText`, `wordWrap`
* **Shape Essentials**
  * 11 functions: `blurRect`, `circle`, `cylinder`, `donut`, `drawShape`, `heart`, `parallelogram`, `polygon`, `rhombus`, `square`, `star`

## Mix and match

Essentials can be used in programs in two ways. The jsDelivr CDN can be used for a lightweight option with a bit of jQuery, or the local builds can be used for a *slightly* faster load time.

### CDN

Use this [jsDelivr tool](https://www.jsdelivr.com/package/gh/bhavjitChauhan/Essentials) or the custom [Essentials Builder](https://bhavjitchauhan.github.io/Essentials/builder.html) to select which components to load in your program. Use the generated URL instead of the default provided in the [README](https://github.com/bhavjitChauhan/Essentials/blob/master/README.md). Note that all Essentials "modules" depend on the Essentials Core.

### Khan Academy

Use the custom [Essentials Builder](https://bhavjitchauhan.github.io/Essentials/builder.html) to select components to use in your program directly. Copy the code from the raw URL and paste it into your program.