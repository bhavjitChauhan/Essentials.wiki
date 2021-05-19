## Modules

<dl>
<dt><a href="#module_Color">Color</a></dt>
<dd></dd>
<dt><a href="#module_Text">Text</a></dt>
<dd></dd>
<dt><a href="#module_Shape">Shape</a></dt>
<dd></dd>
<dt><a href="#module_External">External</a></dt>
<dd></dd>
</dl>

## Members

<dl>
<dt><a href="#WIDTH">WIDTH</a></dt>
<dd><p>Alias for <code>width</code>.</p>
</dd>
<dt><a href="#HEIGHT">HEIGHT</a></dt>
<dd><p>Alias for <code>height</code>.</p>
</dd>
<dt><a href="#HALF_WIDTH">HALF_WIDTH</a></dt>
<dd><p>Alias for <code>WIDTH / 2</code>.</p>
</dd>
<dt><a href="#HALF_HEIGHT">HALF_HEIGHT</a></dt>
<dd><p>Alias for <code>HEIGHT / 2</code>.</p>
</dd>
</dl>

## Functions

<dl>
<dt><a href="#clearLogs">clearLogs()</a></dt>
<dd><p>Alias for <code>_clearLogs()</code>.</p>
</dd>
<dt><a href="#noop">noop()</a></dt>
<dd><p>Literally does nothing. Useful as the default for optional callback arguments.</p>
</dd>
<dt><a href="#restart">restart()</a></dt>
<dd><p>Alias for <code>Program.restart()</code></p>
</dd>
<dt><a href="#attempt">attempt(fn, ...args)</a></dt>
<dd><p>Attempts to invoke a function with the provided arguments, returning either
the result or an error.</p>
</dd>
<dt><a href="#chainAsync">chainAsync(fns)</a></dt>
<dd><p>Calls multiple functions asynchronously.</p>
</dd>
<dt><a href="#clean">clean(fn)</a> ⇒ <code>function</code></dt>
<dd><p>Khan Academy adds a few lines of code to every function created to prevent
the webpage from freezing. This can be a hinderance when running more
resource-intensive code.</p>
</dd>
<dt><a href="#complement">complement(fn)</a> ⇒ <code>function</code></dt>
<dd><p>Returns a function that is the
<a href="https://en.wikipedia.org/wiki/Negation">negation</a> of the given
function</p>
</dd>
<dt><a href="#generateID">generateID([length])</a> ⇒ <code>string</code></dt>
<dd><p>Generates an ID.</p>
</dd>
<dt><a href="#generateUUID">generateUUID()</a> ⇒ <code>string</code></dt>
<dd><p>Generates a
<a href="https://en.wikipedia.org/wiki/Universally_unique_identifier">UUID</a>.</p>
</dd>
<dt><a href="#getColonTime">getColonTime()</a> ⇒ <code>string</code></dt>
<dd><p>Returns a string of the form <code>HH:MM:SS</code>.</p>
</dd>
<dt><a href="#inherit">inherit(subClass, superClass)</a></dt>
<dd><p>Efficiently inherits properties from the parent class to the child class.</p>
</dd>
<dt><a href="#isEmptyFunction">isEmptyFunction(fn)</a></dt>
<dd><p>Checks if function is empty. Does not work for
<a href="https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Functions/Arrow_functions">arrow function expressions</a>.</p>
</dd>
<dt><a href="#isFont">isFont(obj)</a></dt>
<dd><p>Checks if object is a Khan Academy font object.</p>
</dd>
<dt><a href="#isImage">isImage(obj)</a></dt>
<dd><p>Checks if object is a Khan Academy image object.</p>
</dd>
<dt><a href="#isSound">isSound(obj)</a></dt>
<dd><p>Checks if object is a Khan Academy sound object.</p>
</dd>
<dt><a href="#mostPerformant">mostPerformant(fns, [iterations])</a> ⇒ <code>Array</code></dt>
<dd><p>The functions will be called <em>n</em> number of times. Their times will be how
long they took to run <em>n</em> number of times. The more iterations, the more
accurate the result.</p>
<p>Running resource-intensive function may result in an infinite loop error.
This can be can bypassed using the <a href="#clean">clean</a> function.</p>
</dd>
<dt><a href="#pop">pop()</a></dt>
<dd><p>Equivalent to using
<a href="http://processingjs.org/reference/popMatrix_/">popMatrix</a> and
<a href="http://processingjs.org/reference/popStyle_/">popStyle</a>.</p>
</dd>
<dt><a href="#printf">printf(assertion, arguments)</a></dt>
<dd><p>Prints formatted string to canvas console.</p>
</dd>
<dt><a href="#push">push()</a></dt>
<dd><p>Equivalent to using
<a href="http://processingjs.org/reference/pushMatrix_/">pushMatrix</a> and
<a href="http://processingjs.org/reference/pushStyle_/">pushStyle</a>.</p>
</dd>
<dt><a href="#randomInt">randomInt([min], max)</a> ⇒ <code>number</code></dt>
<dd><p>Generates a random integer in a given range.</p>
</dd>
<dt><a href="#showGraphics">showGraphics(x, y, width, height, fn, [renderer])</a></dt>
<dd><p>Shows image of graphics created with <code>createGraphics</code>.</p>
</dd>
<dt><a href="#timeTaken">timeTaken(callback, [id])</a></dt>
<dd><p>Measures the time it takes for a function to execute and logs to browser
console.</p>
</dd>
</dl>

<a name="module_Color"></a>

## Color

* [Color](#module_Color)
    * [~RED](#module_Color..RED)
    * [~GREEN](#module_Color..GREEN)
    * [~BLUE](#module_Color..BLUE)
    * [~linearGradientBackground(startColor, endColor, [direction], [step])](#module_Color..linearGradientBackground)
    * [~radialGradientBackground(startColor, endColor, [step])](#module_Color..radialGradientBackground)
    * [~angularGradientBackground(startColor, endColor, [angle], [step])](#module_Color..angularGradientBackground)
    * [~circularGradientBackground(startColor, endColor, [angle], [step])](#module_Color..circularGradientBackground)
    * [~angularGradient(x, y, width, height, startColor, endColor, [angle], [step])](#module_Color..angularGradient)
    * [~circularGradient(x, y, width, height, startColor, endColor, [angle], [step])](#module_Color..circularGradient)
    * [~hexToRGB(hex)](#module_Color..hexToRGB) ⇒ <code>color</code>
    * [~HSBToRGB(x, [s], [v])](#module_Color..HSBToRGB) ⇒ <code>string</code>
    * [~linearGradient(x, y, width, height, startColor, endColor, [direction], [step])](#module_Color..linearGradient)
    * [~radialGradient(x, y, width, height, startColor, endColor, [step])](#module_Color..radialGradient)
    * [~RGBToHex(x, [g], [b])](#module_Color..RGBToHex) ⇒ <code>string</code>
    * [~RGBToHSB(x, [g], [b])](#module_Color..RGBToHSB) ⇒ <code>string</code>
    * [~toHSB(x, [g], [b])](#module_Color..toHSB) ⇒ <code>color</code> \| <code>array</code>
    * [~toRGB(x, [s], [v])](#module_Color..toRGB) ⇒ <code>color</code> \| <code>array</code>

<a name="module_Color..RED"></a>

### Color~RED
Essentials includes the [CSS color names](w3schools.com/colors/colors_names.asp) in the format
`COLORNAME`.

**Kind**: inner property of [<code>Color</code>](#module_Color)  
**Summary**: Alias for `color(255, 0, 0)`.  
**Example**  
```js
fill(RED);
text('Hello World', 25, 25);
```
**Example**  
```js
let c = color(RED, 50);
fill(c);
square(25, 25, 25);
```
<a name="module_Color..GREEN"></a>

### Color~GREEN
Essentials includes the [CSS color names](w3schools.com/colors/colors_names.asp) in the format
`COLORNAME`.

**Kind**: inner property of [<code>Color</code>](#module_Color)  
**Summary**: Alias for `color(0, 128, 0)`.  
**Example**  
```js
fill(GREEN);
text('Hello World', 25, 25);
```
**Example**  
```js
let c = color(GREEN, 50);
fill(c);
square(25, 25, 25);
```
<a name="module_Color..BLUE"></a>

### Color~BLUE
Essentials includes the [CSS color names](w3schools.com/colors/colors_names.asp) in the format
`COLORNAME`.

**Kind**: inner property of [<code>Color</code>](#module_Color)  
**Summary**: Alias for `color(0, 0, 255)`.  
**Example**  
```js
fill(BLUE);
text('Hello World', 25, 25);
```
**Example**  
```js
let c = color(BLUE, 50);
fill(c);
square(25, 25, 25);
```
<a name="module_Color..linearGradientBackground"></a>

### Color~linearGradientBackground(startColor, endColor, [direction], [step])
For a step size greater than 1, the function draws rectangles of width
`step`. Using a step size greater than 1 is faster for all but diagonal
gradients. It is highly advised to store drawn gradients in images using the
`get` function for use in a draw loop.

**Kind**: inner method of [<code>Color</code>](#module_Color)  
**Summary**: Alias for `linearGradient` that draws a linear gradient from `startColor` to
`endColor` in the form of a rectangle filling the entire canvas.  
**See**: [linearGradient](linearGradient)  

| Param | Type | Default | Description |
| --- | --- | --- | --- |
| startColor | <code>color</code> |  | starting color |
| endColor | <code>color</code> |  | ending color |
| [direction] | <code>LEFT</code> \| <code>RIGHT</code> \| <code>TOP</code> \| <code>UP</code> \| <code>BOTTOM</code> \| <code>DOWN</code> \| <code>TOP\_LEFT</code> \| <code>TOP\_RIGHT</code> \| <code>BOTTOM\_RIGHT</code> \| <code>BOTTOM\_LEFT</code> | <code>RIGHT</code> | direction of gradient |
| [step] | <code>number</code> | <code>5</code> | step size |

<a name="module_Color..radialGradientBackground"></a>

### Color~radialGradientBackground(startColor, endColor, [step])
For a step size greater than 1, the function draws ellipses of width `step`.
Using a step size greater than 1 is faster. It is highly advised to store
drawn gradients in images using the `get` function for use in a draw loop.

**Kind**: inner method of [<code>Color</code>](#module_Color)  
**Summary**: Alias for `radialGradient` that draws a radial gradient from `startColor` to
`endColor` in the form of an ellipse filling the entire canvas.  
**See**: [radialGradient](radialGradient)  

| Param | Type | Default | Description |
| --- | --- | --- | --- |
| startColor | <code>color</code> |  | starting color |
| endColor | <code>color</code> |  | ending color |
| [step] | <code>number</code> | <code>5</code> | step size |

<a name="module_Color..angularGradientBackground"></a>

### Color~angularGradientBackground(startColor, endColor, [angle], [step])
For a step size greater than 1, the function draws triangles of base `step`.
Using a step size greater than 1 is faster. It is highly advised to store
drawn gradients in images using the `get` function for use in a draw loop.
Use the `smooth` function to prevent jagged edges.

**Kind**: inner method of [<code>Color</code>](#module_Color)  
**Summary**: Alias for `angularGradient` that draws an angular gradient from `startColor`
to `endColor` in the form of an ellipse filling the entire canvas.  
**See**: [angularGradient](angularGradient)  

| Param | Type | Default | Description |
| --- | --- | --- | --- |
| startColor | <code>color</code> |  | starting color |
| endColor | <code>color</code> |  | ending color |
| [angle] | <code>number</code> | <code>0</code> | start angle of the gradient in degrees |
| [step] | <code>number</code> | <code>5</code> | step size |

<a name="module_Color..circularGradientBackground"></a>

### Color~circularGradientBackground(startColor, endColor, [angle], [step])
For a step size greater than 1, the function draws triangles of base `step`.
Using a step size greater than 1 is faster. It is highly advised to store
drawn gradients in images using the `get` function for use in a draw loop.
Use the `smooth` function to prevent jagged edges.

**Kind**: inner method of [<code>Color</code>](#module_Color)  
**Summary**: Alias for `circularGradient` that draws an circular gradient from
`startColor` to `endColor` in the form of an ellipse filling the entire
canvas.  
**See**: [circularGradient](circularGradient)  

| Param | Type | Default | Description |
| --- | --- | --- | --- |
| startColor | <code>color</code> |  | starting color |
| endColor | <code>color</code> |  | ending color |
| [angle] | <code>number</code> | <code>0</code> | start angle of the gradient in degrees |
| [step] | <code>number</code> | <code>5</code> | step size |

<a name="module_Color..angularGradient"></a>

### Color~angularGradient(x, y, width, height, startColor, endColor, [angle], [step])
For a step size greater than 1, the function draws triangles of base `step`.
Using a step size greater than 1 is faster. It is highly advised to store
drawn gradients in images using the `get` function for use in a draw loop.
Use the `smooth` function to prevent jagged edges.

**Kind**: inner method of [<code>Color</code>](#module_Color)  
**Summary**: Draws an angular gradient from `startColor` to `endColor` in the form of an
ellipse.  

| Param | Type | Default | Description |
| --- | --- | --- | --- |
| x | <code>number</code> |  | x-coordinate of the top-left corner the gradient |
| y | <code>number</code> |  | y-coordinate of the top-left corner the gradient |
| width | <code>number</code> |  | width of the gradient |
| height | <code>number</code> |  | height of the gradient |
| startColor | <code>color</code> |  | starting color |
| endColor | <code>color</code> |  | ending color |
| [angle] | <code>number</code> | <code>0</code> | start angle of the gradient in degrees |
| [step] | <code>number</code> | <code>5</code> | step size |

**Example**  
```js
angularGradient(25, 25, 100, 100, RED, YELLOW);
// expected outcome: angular gradient from red to yellow
```
**Example**  
```js
angularGradient(150, 25, 100, 100, PURPLE, PINK, 90);
// expected outcome: angular gradient from purple to pink rotated 90 degrees
```
**Example**  
```js
angularGradient(275, 25, 100, 100, GREEN, LIGHTBLUE, 0, 25);
// expected outcome: angular gradient from green to light blue in strips of thickness 25
```
<a name="module_Color..circularGradient"></a>

### Color~circularGradient(x, y, width, height, startColor, endColor, [angle], [step])
For a step size greater than 1, the function draws triangles of base `step`.
Using a step size greater than 1 is faster. It is highly advised to store
drawn gradients in images using the `get` function for use in a draw loop.
Use the `smooth` function to prevent jagged edges.

**Kind**: inner method of [<code>Color</code>](#module_Color)  
**Summary**: Draws an circular gradient from `startColor` to `endColor` in the form of an
ellipse.  

| Param | Type | Default | Description |
| --- | --- | --- | --- |
| x | <code>number</code> |  | x-coordinate of the top-left corner the gradient |
| y | <code>number</code> |  | y-coordinate of the top-left corner the gradient |
| width | <code>number</code> |  | width of the gradient |
| height | <code>number</code> |  | height of the gradient |
| startColor | <code>color</code> |  | starting color |
| endColor | <code>color</code> |  | ending color |
| [angle] | <code>number</code> | <code>0</code> | start angle of the gradient in degrees |
| [step] | <code>number</code> | <code>5</code> | step size |

**Example**  
```js
circularGradient(25, 25, 100, 100, RED, YELLOW);
// expected outcome: circular gradient from red to yellow
```
**Example**  
```js
circularGradient(150, 25, 100, 100, PURPLE, PINK, 90);
// expected outcome: circular gradient from purple to pink rotated 90 degrees
```
**Example**  
```js
circularGradient(275, 25, 100, 100, GREEN, LIGHTBLUE, 0, 25);
// expected outcome: circular gradient from green to light blue in strips of thickness 25
```
<a name="module_Color..hexToRGB"></a>

### Color~hexToRGB(hex) ⇒ <code>color</code>
Converts hex to RGB color type.

**Kind**: inner method of [<code>Color</code>](#module_Color)  
**Returns**: <code>color</code> - RGB color value  

| Param | Type | Description |
| --- | --- | --- |
| hex | <code>string</code> | Hex color value, optional `#`; can be shorthand |

**Example**  
```js
let c = hexToRGB('#fff');
println(c);
// expected output: -1
background(c);
// expected outcome: white background
```
<a name="module_Color..HSBToRGB"></a>

### Color~HSBToRGB(x, [s], [v]) ⇒ <code>string</code>
Converts HSB to RGB color type.

**Kind**: inner method of [<code>Color</code>](#module_Color)  
**Returns**: <code>string</code> - RGB color value  

| Param | Type | Description |
| --- | --- | --- |
| x | <code>number</code> \| <code>color</code> | Hue value or color |
| [s] | <code>number</code> | Saturation value |
| [v] | <code>number</code> | Brightness value |

**Example**  
```js
let c = HSBToRGB(85, 255, 255);
println(c);
// expected output: -16711936
background(c);
// expected outcome: green background
```
<a name="module_Color..linearGradient"></a>

### Color~linearGradient(x, y, width, height, startColor, endColor, [direction], [step])
For a step size greater than 1, the function draws rectangles of width
`step`. Using a step size greater than 1 is faster for all but diagonal
gradients. It is highly advised to store drawn gradients in images using the
`get` function for use in a draw loop.

**Kind**: inner method of [<code>Color</code>](#module_Color)  
**Summary**: Draws a linear gradient from `startColor` to `endColor` in the form of a rectangle.  

| Param | Type | Default | Description |
| --- | --- | --- | --- |
| x | <code>number</code> |  | x-coordinate of the gradient |
| y | <code>number</code> |  | y-coordinate of the gradient |
| width | <code>number</code> |  | width of the gradient |
| height | <code>number</code> |  | height of the gradient |
| startColor | <code>color</code> |  | starting color |
| endColor | <code>color</code> |  | ending color |
| [direction] | <code>LEFT</code> \| <code>RIGHT</code> \| <code>TOP</code> \| <code>UP</code> \| <code>BOTTOM</code> \| <code>DOWN</code> \| <code>TOP\_LEFT</code> \| <code>TOP\_RIGHT</code> \| <code>BOTTOM\_RIGHT</code> \| <code>BOTTOM\_LEFT</code> | <code>RIGHT</code> | direction of gradient |
| [step] | <code>number</code> | <code>5</code> | step size |

**Example**  
```js
linearGradient(25, 25, 100, 100, RED, YELLOW);
// expected outcome: linear gradient from left to right; red to yellow
```
**Example**  
```js
linearGradient(150, 25, 100, 100, PURPLE, PINK, TOP_RIGHT);
// expected outcome: linear gradient from bottom-left to top-right; purple to pink
```
**Example**  
```js
linearGradient(275, 25, 100, 100, GREEN, LIGHTBLUE, BOTTOM_RIGHT, 10);
// expected outcome: linear gradient from top-left to bottom-right; green to light blue in strips of thickness 10
```
<a name="module_Color..radialGradient"></a>

### Color~radialGradient(x, y, width, height, startColor, endColor, [step])
For a step size greater than 1, the function draws ellipses of width `step`.
Using a step size greater than 1 is faster. It is highly advised to store
drawn gradients in images using the `get` function for use in a draw loop.

**Kind**: inner method of [<code>Color</code>](#module_Color)  
**Summary**: Draws a radial gradient from `startColor` to `endColor` in the form of an
ellipse.  

| Param | Type | Default | Description |
| --- | --- | --- | --- |
| x | <code>number</code> |  | x-coordinate of center of the gradient |
| y | <code>number</code> |  | y-coordinate of center the gradient |
| width | <code>number</code> |  | width of the gradient |
| height | <code>number</code> |  | height of the gradient |
| startColor | <code>color</code> |  | starting color |
| endColor | <code>color</code> |  | ending color |
| [step] | <code>number</code> | <code>5</code> | step size |

**Example**  
```js
radialGradient(100, 100, 100, 100, RED, YELLOW);
// expected outcome: radial gradient from red to yellow
```
**Example**  
```js
radialGradient(250, 100, 100, 100, PURPLE, PINK, 10);
// expected outcome: radial gradient from purple to pink with step size 10
```
<a name="module_Color..RGBToHex"></a>

### Color~RGBToHex(x, [g], [b]) ⇒ <code>string</code>
Converts RGB to hex color type.

**Kind**: inner method of [<code>Color</code>](#module_Color)  
**Returns**: <code>string</code> - Hex color value  

| Param | Type | Description |
| --- | --- | --- |
| x | <code>number</code> \| <code>color</code> | Red value or color |
| [g] | <code>number</code> | Green value |
| [b] | <code>number</code> | Blue value |

**Example**  
```js
println(RGBToHex(255, 0, 0));
// expected output: #ff0000
```
**Example**  
```js
let c = RED;
println(RGBToHex(c));
// expected output: #ff0000
```
<a name="module_Color..RGBToHSB"></a>

### Color~RGBToHSB(x, [g], [b]) ⇒ <code>string</code>
Converts RGB to HSB color type.

**Kind**: inner method of [<code>Color</code>](#module_Color)  
**Returns**: <code>string</code> - HSB color value  

| Param | Type | Description |
| --- | --- | --- |
| x | <code>number</code> \| <code>color</code> | Red value or color |
| [g] | <code>number</code> | Green value |
| [b] | <code>number</code> | Blue value |

**Example**  
```js
let c = RGBToHSB(255, 0, 0);
println(c);
// expected output: -65536
colorMode(HSB);
background(c);
// expected outcome: red background
```
<a name="module_Color..toHSB"></a>

### Color~toHSB(x, [g], [b]) ⇒ <code>color</code> \| <code>array</code>
Converts hex or RGB to HSB color value.

**Kind**: inner method of [<code>Color</code>](#module_Color)  
**Returns**: <code>color</code> \| <code>array</code> - RGB color value or RGB values array  

| Param | Type | Description |
| --- | --- | --- |
| x | <code>string</code> \| <code>color</code> | Hex, red or HSB color value |
| [g] | <code>number</code> | Green value |
| [b] | <code>number</code> | Blue value |

**Example**  
```js
colorMode(HSB);
background(toHSB('fff'));
// expected outcome: white background
```
**Example**  
```js
colorMode(HSB);
background(toHSB(255, 0, 0));
// expected outcome: red background
```
**Example**  
```js
println(toHSB(-1))
// expected output: [0, 0, 255]
```
<a name="module_Color..toRGB"></a>

### Color~toRGB(x, [s], [v]) ⇒ <code>color</code> \| <code>array</code>
Converts hex or HSB to RGB color value.

**Kind**: inner method of [<code>Color</code>](#module_Color)  
**Returns**: <code>color</code> \| <code>array</code> - RGB color value or RGB values array  

| Param | Type | Description |
| --- | --- | --- |
| x | <code>string</code> \| <code>color</code> | Hex, hue or RGB color value |
| [s] | <code>number</code> | Saturation value |
| [v] | <code>number</code> | Brightness value |

**Example**  
```js
background(toRGB('fff'));
// expected outcome: white background
```
**Example**  
```js
background(toRGB(0, 255, 255));
// expected outcome: red background
```
**Example**  
```js
println(toRGB(-1))
// expected output: [255, 255, 255]
```
<a name="module_Text"></a>

## Text

* [Text](#module_Text)
    * [~fastGradientText(string, x, y, startColor, endColor)](#module_Text..fastGradientText)
    * [~font(name, [size], ...properties)](#module_Text..font) ⇒ <code>font</code>
    * [~format(str)](#module_Text..format) ⇒ <code>string</code>
    * [~highlightText(string, x, y, [highlightColor])](#module_Text..highlightText)
    * [~formatDuration(ms)](#module_Text..formatDuration) ⇒ <code>string</code>
    * [~lightOrDarkText(backgroundColor)](#module_Text..lightOrDarkText) ⇒ <code>number</code>
    * [~multicoloredText(string, x, y)](#module_Text..multicoloredText)
    * [~obfuscate(str)](#module_Text..obfuscate) ⇒ <code>string</code>
    * [~ordinalSuffix(n)](#module_Text..ordinalSuffix) ⇒ <code>string</code>
    * [~outlineText(string, x, y, [outlineColor])](#module_Text..outlineText)
    * [~pluralize(value, word, [plural])](#module_Text..pluralize)
    * [~removeNonASCII(str)](#module_Text..removeNonASCII) ⇒ <code>string</code>
    * [~toCamelCase(str)](#module_Text..toCamelCase) ⇒ <code>string</code>
    * [~toKebabCase(str)](#module_Text..toKebabCase) ⇒ <code>string</code>
    * [~toSnakeCase(str)](#module_Text..toSnakeCase) ⇒ <code>string</code>
    * [~toTitleCase(str)](#module_Text..toTitleCase) ⇒ <code>string</code>
    * [~underlineText(string, x, y, [underlineColor], [underlineWeight])](#module_Text..underlineText)
    * [~wordWrap(str, max, [br])](#module_Text..wordWrap)

<a name="module_Text..fastGradientText"></a>

### Text~fastGradientText(string, x, y, startColor, endColor)
Fast gradient by filling each character with a different color as opposed to
masking the text with the gradient.

**Kind**: inner method of [<code>Text</code>](#module_Text)  
**See**: [font](font)  

| Param | Type | Description |
| --- | --- | --- |
| string | <code>string</code> |  |
| x | <code>number</code> | x-coordinate of text |
| y | <code>number</code> | y-coordinate of text |
| startColor | <code>color</code> | starting color |
| endColor | <code>color</code> | ending color |

**Example**  
```js
font('sans-serif', 25);
fastGradientText('Hello World', 10, textAscent() * 2, RED, YELLOW);
// expected outcome: 'Hello World' with gradient fill from red to yellow
```
**Example**  
```js
font('sans-serif', 25, 'bold');
fastGradientText('Hello\nWorld', 10, textAscent() * 4, PURPLE, PINK);
// expected outcome: 'Hello World', bold, with gradient fill from purple to pink in two lines
```
<a name="module_Text..font"></a>

### Text~font(name, [size], ...properties) ⇒ <code>font</code>
Sets font, size and other [CSS font properties](https://developer.mozilla.org/en-US/docs/Web/CSS/font).

**Kind**: inner method of [<code>Text</code>](#module_Text)  
**Returns**: <code>font</code> - Created font  

| Param | Type | Description |
| --- | --- | --- |
| name | <code>string</code> \| <code>font</code> | Name of font or font |
| [size] | <code>number</code> | Font size |
| ...properties | <code>string</code> | CSS font properties |

**Example**  
```js
fill(BLACK);
font('Arial', 30, 'bold');
text('Hello World', 100, 100);
// expected outcome: 'Hello World' in bold Arial font
```
**Example**  
```js
let f = font('Arial', 'bold');
textSize(30);
text('Hello World', 100, 100);
// expected outcome: 'Hello World' in normal Arial normal size font
// `textSize()` should not be used with `font()`

// Instead, use `font()`
font(f, 30);
text('Hello World', 100, 200);
// expected outcome: 'Hello World' in bold Arial size 30 font
```
**Example**  
```js
// Use the `-call` parameter to prevent the font automatically being set
// This functionality is useful when defining font variables
let f = font('serif', '-call');
text('Hello World', 100, 100);
// expected outcome: the text will still be in normal Arial font
font(f);
text('Hello World', 100, 200);
// expected outcome: the text will be in serif font
```
**Example**  
```js
let f = font('Arial', 'bold', 'italic');
text('Hello World', 100, 100);
// expected outcome: 'Hello World' in bold and italic Arial font

// Use the negate syntax to remove properties from fonts
font(f, '-bold');
text('Hello World', 100, 200);
// expected outcome: 'Hello World' in italic Arial font
```
<a name="module_Text..format"></a>

### Text~format(str) ⇒ <code>string</code>
Formats string similar to [template literals](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Template_literals)
in ES6

**Kind**: inner method of [<code>Text</code>](#module_Text)  
**Returns**: <code>string</code> - formatted string  

| Param | Type |
| --- | --- |
| str | <code>string</code> | 

**Example**  
```js
println(format('PI is ${Math.PI.toFixed(2)}'))
// expected output: PI is 3.14
```
**Example**  
```js
println(format('${millis()}ms elapsed'));
// expected outcome: value of millis() + 'ms elapsed'
```
<a name="module_Text..highlightText"></a>

### Text~highlightText(string, x, y, [highlightColor])
Draws a string with a highlight background.

**Kind**: inner method of [<code>Text</code>](#module_Text)  

| Param | Type | Default | Description |
| --- | --- | --- | --- |
| string | <code>string</code> |  |  |
| x | <code>number</code> |  | x-coordinate of text |
| y | <code>number</code> |  | y-coordinate of text |
| [highlightColor] | <code>number</code> | <code>YELLOW</code> | color of highlight background |

**Example**  
```js
let str = 'Highlighted\nText';
fill(BLACK);
highlightText(str, 25, 25);
```
**Example**  
```js
let str = 'Highlighted\nText';
fill(LIGHTGREEN);
highlightText(str, 25, 25, BLACK);
```
<a name="module_Text..formatDuration"></a>

### Text~formatDuration(ms) ⇒ <code>string</code>
Converts milliseconds to a readable format of duration.

**Kind**: inner method of [<code>Text</code>](#module_Text)  
**Returns**: <code>string</code> - Readable format of duration.  
**Link**: https://www.30secondsofcode.org/js/s/format-duration  

| Param | Type | Description |
| --- | --- | --- |
| ms | <code>number</code> | Duration in milliseconds |

**Example**  
```js
let martianDay = 88775244;
console.log(formatDuration(martianDay));
// expected output: '1 day, 39 minutes, 35 seconds, 244 milliseconds'
```
<a name="module_Text..lightOrDarkText"></a>

### Text~lightOrDarkText(backgroundColor) ⇒ <code>number</code>
Determines if text should be black or white based on background color.

**Kind**: inner method of [<code>Text</code>](#module_Text)  
**Returns**: <code>number</code> - Color of text  

| Param | Type | Description |
| --- | --- | --- |
| backgroundColor | <code>number</code> | Color of background |

**Example**  
```js
let h = 0,
    s = 0,
    b = 0;
colorMode(HSB);
textAlign(CENTER, CENTER);
textSize(50);
draw = function() {
    h = frameCount % 255;
    s = frameCount % 255;
    b = frameCount % 255;
    let c = color(h, s, b);
    background(c);
    fill(lightOrDarkText(hex(h, 2) + hex(s, 2) + hex(b, 2)));
    text("TEXT", width / 2, height / 2);
};
```
<a name="module_Text..multicoloredText"></a>

### Text~multicoloredText(string, x, y)
Draws text with multiple colors that are passed in using special syntax.

**Kind**: inner method of [<code>Text</code>](#module_Text)  

| Param | Type | Description |
| --- | --- | --- |
| string | <code>string</code> |  |
| x | <code>number</code> | x-coordinate of text |
| y | <code>number</code> | y-coordinate of text |

**Example**  
```js
let str = 'Multi-[255,0,0]Colored\n[0,255,0]Text';
fill(BLUE);
multicoloredText(str, 25, 25);
```
<a name="module_Text..obfuscate"></a>

### Text~obfuscate(str) ⇒ <code>string</code>
Obfuscate strings as hexadecimal and unicode escape characters.

**Kind**: inner method of [<code>Text</code>](#module_Text)  
**Returns**: <code>string</code> - obfuscated string  
**Link**: https://www.khanacademy.org/cs/-/4812748875104256  

| Param | Type |
| --- | --- |
| str | <code>string</code> | 

**Example**  
```js
let str = 'Hello World';
let obfuscated = obfuscate(str);
println(obfuscated);
// expected output: \x48\x65\x6c\x6c\x6f\x20\x57\x6f\x72\x6c\x64
println('\x48\x65\x6c\x6c\x6f\x20\x57\x6f\x72\x6c\x64');
// expected output: Hello World
```
**Example**  
```js
println(str.obfuscate());
// expected output: \x48\x65\x6c\x6c\x6f\x20\x57\x6f\x72\x6c\x64 
```
<a name="module_Text..ordinalSuffix"></a>

### Text~ordinalSuffix(n) ⇒ <code>string</code>
Takes a number and returns it as a string with the correct ordinal indicator
suffix.

**Kind**: inner method of [<code>Text</code>](#module_Text)  
**Returns**: <code>string</code> - Number with ordinal suffix.  
**Link**: https://www.30secondsofcode.org/js/s/to-ordinal-suffix  

| Param | Type | Description |
| --- | --- | --- |
| n | <code>number</code> \| <code>string</code> | Number |

**Example**  
```js
println(ordinalSuffix(123));
// expected output: '123rd'
```
<a name="module_Text..outlineText"></a>

### Text~outlineText(string, x, y, [outlineColor])
Draws text with an outline.

**Kind**: inner method of [<code>Text</code>](#module_Text)  

| Param | Type | Default | Description |
| --- | --- | --- | --- |
| string | <code>string</code> |  |  |
| x | <code>number</code> |  | x-coordinate of text |
| y | <code>number</code> |  | y-coordinate of text |
| [outlineColor] | <code>color</code> | <code>BLACK</code> | color of outline |

**Example**  
```js
let str = 'Outlined\nText';
outlineText(str, 25, 25);
```
**Example**  
```js
let str = 'Outlined\nText';
fill(BLACK);
outlineText(str, 25, 25, ORANGE);
```
<a name="module_Text..pluralize"></a>

### Text~pluralize(value, word, [plural])
Returns the singular or plural form of the word based on the input number,
using an optional dictionary if supplied.

**Kind**: inner method of [<code>Text</code>](#module_Text)  
**Link**: https://www.30secondsofcode.org/js/s/pluralize  
**See**: [printf](#printf)  

| Param | Type | Default | Description |
| --- | --- | --- | --- |
| value | <code>number</code> |  | Number of items |
| word | <code>string</code> |  | Word to pluralize |
| [plural] | <code>string</code> | <code>&quot;word+&#x27;s&#x27;&quot;</code> | Custom pluralized form |

**Example**  
```js
let apples;
const printApples = function() {
    printf('% %.', apples, pluralize(apples, 'apple'));
}
apples = 2;
printApples();
// expected output: '2 apples.'
apples = 1;
printApples();
// expected output: '1 apple.'
```
**Example**  
```js
let people = 2;
printf('% %.', people, pluralize(people, 'person', 'people'));
// expected output: '2 people.'
```
<a name="module_Text..removeNonASCII"></a>

### Text~removeNonASCII(str) ⇒ <code>string</code>
Removes non-ACII characters from string.

**Kind**: inner method of [<code>Text</code>](#module_Text)  
**Returns**: <code>string</code> - formatted string  
**Link**: https://www.30secondsofcode.org/js/s/remove-non-ascii  

| Param | Type |
| --- | --- |
| str | <code>string</code> | 

**Example**  
```js
let str = 'Hello 😀';
let strippedStr = removeNonASCII(str);
println(strippedStr)
// expected output: 'Hello '
```
**Example**  
```js
println(str.removeNonASCII());
// expected output: 'Hello '
```
<a name="module_Text..toCamelCase"></a>

### Text~toCamelCase(str) ⇒ <code>string</code>
Converts string to [camel case](https://github.com/bhavjitChauhan/Essentials/wiki/Text-Cases).

**Kind**: inner method of [<code>Text</code>](#module_Text)  
**Returns**: <code>string</code> - string in camel case  
**Link**: https://www.30secondsofcode.org/js/s/to-camel-case  

| Param | Type |
| --- | --- |
| str | <code>string</code> | 

**Example**  
```js
println(toCamelCase('normal text'));
// expected output: 'normalText'
```
**Example**  
```js
println(toCamelCase('kebab-case'));
// expected output: 'kebabCase'
```
**Example**  
```js
println(toCamelCase('snake_case'));
// expected output: 'snakeCase'
```
**Example**  
```js
println('normal text'.toCamelCase());
// expected output: 'normalText'
```
<a name="module_Text..toKebabCase"></a>

### Text~toKebabCase(str) ⇒ <code>string</code>
Converts string to [kebab case](https://github.com/bhavjitChauhan/Essentials/wiki/Text-Cases).

**Kind**: inner method of [<code>Text</code>](#module_Text)  
**Returns**: <code>string</code> - string in kebab case  
**Link**: https://www.30secondsofcode.org/js/s/to-kebab-case  

| Param | Type |
| --- | --- |
| str | <code>string</code> | 

**Example**  
```js
println(toKebabCase('normal text'));
// expected output: 'normal-text'
```
**Example**  
```js
println(toKebabCase('camelCase'));
// expected output: 'camel-case'
```
**Example**  
```js
println(toKebabCase('snake_case'));
// expected output: 'snake-case'
```
**Example**  
```js
println('normal text'.toKebabCase());
// expected output: 'normal-text'
```
<a name="module_Text..toSnakeCase"></a>

### Text~toSnakeCase(str) ⇒ <code>string</code>
Converts string to [snake case](https://github.com/bhavjitChauhan/Essentials/wiki/Text-Cases).

**Kind**: inner method of [<code>Text</code>](#module_Text)  
**Returns**: <code>string</code> - string in snake case  
**Link**: https://www.30secondsofcode.org/js/s/to-snake-case  

| Param | Type |
| --- | --- |
| str | <code>string</code> | 

**Example**  
```js
println(toSnakeCase('normal text'));
// expected output: 'normal_text'
```
**Example**  
```js
println(toSnakeCase('camelCase'));
// expected output: 'camel_case'
```
**Example**  
```js
println(toSnakeCase('kebab-case'));
// expected output: 'kebab_case'
```
**Example**  
```js
println('normal text'.toSnakeCase());
// expected output: 'normal_text'
```
<a name="module_Text..toTitleCase"></a>

### Text~toTitleCase(str) ⇒ <code>string</code>
Converts string to [title case](https://github.com/bhavjitChauhan/Essentials/wiki/Text-Cases).

**Kind**: inner method of [<code>Text</code>](#module_Text)  
**Returns**: <code>string</code> - string in title case  
**Link**: https://www.30secondsofcode.org/js/s/to-title-case  

| Param | Type |
| --- | --- |
| str | <code>string</code> | 

**Example**  
```js
println(toTitleCase('normal text'));
// expected output: 'Normal Text'
```
**Example**  
```js
println(toTitleCase('camelCase'));
// expected output: 'Camel Case'
```
**Example**  
```js
println(toTitleCase('kebab-case'));
// expected output: 'Kebab Case'
```
**Example**  
```js
println(toTitleCase('snake_case'));
// expected output: 'Snake Case'
```
**Example**  
```js
println('normal text'.toTitleCase());
// expected output: 'Normal Text'
```
<a name="module_Text..underlineText"></a>

### Text~underlineText(string, x, y, [underlineColor], [underlineWeight])
Draws text underlined.

**Kind**: inner method of [<code>Text</code>](#module_Text)  

| Param | Type | Default | Description |
| --- | --- | --- | --- |
| string | <code>string</code> |  | Text to be underlined |
| x | <code>number</code> |  | x-coordinate value |
| y | <code>number</code> |  | y-coordinate value |
| [underlineColor] | <code>color</code> | <code>BLACK</code> | Color of underline |
| [underlineWeight] | <code>number</code> |  | Weight of underline |

**Example**  
```js
let str = 'Underlined\nText';
fill(BLACK);
underlineText(str, 25, 25);
```
**Example**  
```js
let str = 'Underlined\nText';
fill(BLACK);
underlineText(str, 25, 25, RED, 5);
```
<a name="module_Text..wordWrap"></a>

### Text~wordWrap(str, max, [br])
Wraps a string to a given number of characters using a string break
character.

**Kind**: inner method of [<code>Text</code>](#module_Text)  
**Link**: https://www.30secondsofcode.org/js/s/word-wrap  

| Param | Type | Default | Description |
| --- | --- | --- | --- |
| str | <code>string</code> |  | String to be wrapped |
| max | <code>number</code> |  | Maximum number of characters per line |
| [br] | <code>string</code> | <code>&quot;&#x27;\\n&#x27;&quot;</code> | Custom break character |

**Example**  
```js
let str = 'This string should have a maximum line length of thirty-two characters.';
let wrappedStr = wordWrap(str, 32);
println(wrappedStr);
// expected output: 
// 'This string should have a
// maximum line length of
// thirty-two characters.'
let customWrappedStr = wordWrap(str, 32, '<br>');
println(customWrappedStr);
// expected output: 'This string should have a<br>maximum line length of<br>thirty-two characters.'
```
<a name="module_Shape"></a>

## Shape

* [Shape](#module_Shape)
    * [~blurRect(x, y, width, height, size)](#module_Shape..blurRect)
    * [~circle(x, y, radius)](#module_Shape..circle)
    * [~cylinder(x, y, width, height)](#module_Shape..cylinder)
    * [~dashedEdge(x, y, length, [angle], [dashLength], [spacing], [endDash], [endPoint])](#module_Shape..dashedEdge)
    * [~dashedLine(x1, y1, x2, y2, [dashLength], [spacing], [endDash], [endPoint])](#module_Shape..dashedLine)
    * [~donut(x, y, majorDiameter, minorDiameter)](#module_Shape..donut)
    * [~dottedEdge(x, y, length, [angle], [spacing], [endPoint])](#module_Shape..dottedEdge)
    * [~dottedLine(x1, y1, x2, y2, [spacing], [endPoint])](#module_Shape..dottedLine)
    * [~drawShape(fn, [close], [mode])](#module_Shape..drawShape)
    * [~edge(x, y, length, [angle])](#module_Shape..edge)
    * [~heart(x, y, radius)](#module_Shape..heart)
    * [~parallelogram(ax, ay, bx, by, cx, cy)](#module_Shape..parallelogram)
    * [~polygon(x, y, sides, radius, [rotation])](#module_Shape..polygon)
    * [~rectangle(x, y, width, height, [tl], [tr], [br], [bl])](#module_Shape..rectangle)
    * [~rhombus(ax, ay, bx, by, cx, cy)](#module_Shape..rhombus)
    * [~square(x, y, side, [tl], [tr], [br], [bl])](#module_Shape..square)
    * [~star(x, y, externalRadius, [spikes], [rotation])](#module_Shape..star)
    * [~trapezoid(x, y, height, topBase, bottomBase)](#module_Shape..trapezoid)

<a name="module_Shape..blurRect"></a>

### Shape~blurRect(x, y, width, height, size)
Faster blur effect on a rectangular selection.

**Kind**: inner method of [<code>Shape</code>](#module_Shape)  

| Param | Type | Description |
| --- | --- | --- |
| x | <code>number</code> | x-coordinate of the rectangle |
| y | <code>number</code> | y-coordinate of the rectangle |
| width | <code>number</code> | width of the rectangle |
| height | <code>number</code> | height of the rectangle |
| size | <code>number</code> | intensity of blur |

<a name="module_Shape..circle"></a>

### Shape~circle(x, y, radius)
Alias for `ellipse()` without the separate `width` and `height` parameters.

**Kind**: inner method of [<code>Shape</code>](#module_Shape)  

| Param | Type | Description |
| --- | --- | --- |
| x | <code>number</code> | x-coordinate of the circle |
| y | <code>number</code> | y-coordinate of the circle |
| radius | <code>number</code> | radius of the circle |

<a name="module_Shape..cylinder"></a>

### Shape~cylinder(x, y, width, height)
Draws a 2D cylinder.

**Kind**: inner method of [<code>Shape</code>](#module_Shape)  
**Link**: https://www.khanacademy.org/cs/-/5157537806548992  

| Param | Type | Description |
| --- | --- | --- |
| x | <code>number</code> | x-coordinate of cylinder |
| y | <code>number</code> | y-coordinate of cylinder |
| width | <code>number</code> |  |
| height | <code>number</code> |  |

**Example**  
```js
cylinder(100, 100, 100, 50);
```
<a name="module_Shape..dashedEdge"></a>

### Shape~dashedEdge(x, y, length, [angle], [dashLength], [spacing], [endDash], [endPoint])
If `endDash` is true, a dash will be drawn of smaller length than defined by
`dashLength` to finish the line. If `endPoint` is true, a point will be drawn
at the end point. Use the `smooth` function to prevent jagged dashes.

**Kind**: inner method of [<code>Shape</code>](#module_Shape)  
**Summary**: Draws a dashed line of a given length and at a given angle.  
**See**

- [dottedEdge](dottedEdge)
- [edge](edge)


| Param | Type | Default | Description |
| --- | --- | --- | --- |
| x | <code>number</code> |  | x-coordinate of the start point |
| y | <code>number</code> |  | y-coordinate of the start point |
| length | <code>number</code> |  | length of line |
| [angle] | <code>number</code> | <code>0</code> | angle of line |
| [dashLength] | <code>number</code> | <code>10</code> | length of dash |
| [spacing] | <code>number</code> | <code>10</code> | spacing between points |
| [endDash] | <code>boolean</code> | <code>true</code> | draw dash at end |
| [endPoint] | <code>boolean</code> | <code>true</code> | draw point at end point |

**Example**  
```js
strokeWeight(3);
dashedEdge(50, 50, 300, 0);
// expected outcome: straight dashed edge
```
**Example**  
```js
dashedEdge(50, 75, 300, 0, 5, 10);
// expected outcome: straight dashed edge with a dash length of 5 and spacing of 10
```
**Example**  
```js
dashedEdge(50, 100, 300, 0, 5, 10, false, false);
// expected outcome: straight dashed edge and no end point
```
**Example**  
```js
dashedEdge(50, 125, 302.5, 0, 10, 5);
// expected outcome: straight dashed edge and an end dash
```
**Example**  
```js
dashedEdge(50, 150, 302.5, 0, 10, 5, false);
// expected outcome: straight dashed edge and no end dash
```
<a name="module_Shape..dashedLine"></a>

### Shape~dashedLine(x1, y1, x2, y2, [dashLength], [spacing], [endDash], [endPoint])
If `endDash` is true, a dash will be drawn of smaller length than defined by
`dashLength` to finish the line. If `endPoint` is true, a point will be drawn
at (x2, y2). Use the `smooth` function to prevent jagged dashes.

**Kind**: inner method of [<code>Shape</code>](#module_Shape)  
**Summary**: Draws a dashed line.  
**See**: [dottedLine](dottedLine)  

| Param | Type | Default | Description |
| --- | --- | --- | --- |
| x1 | <code>number</code> |  | x-coordinate of the start point |
| y1 | <code>number</code> |  | y-coordinate of the start point |
| x2 | <code>number</code> |  | x-coordinate of the end point |
| y2 | <code>number</code> |  | y-coordinate of the end point |
| [dashLength] | <code>number</code> | <code>10</code> | length of dash |
| [spacing] | <code>number</code> | <code>10</code> | spacing between points |
| [endDash] | <code>boolean</code> | <code>true</code> | draw dash at end |
| [endPoint] | <code>boolean</code> | <code>true</code> | draw point at end point |

**Example**  
```js
strokeWeight(3);
dashedLine(50, 50, 350, 50);
// expected outcome: straight dashed line
```
**Example**  
```js
dashedLine(50, 75, 350, 75, 5, 10);
// expected outcome: straight dashed line with a dash length of 5 and spacing of 10
```
**Example**  
```js
dashedLine(50, 100, 350, 100, 5, 10, false, false);
// expected outcome: straight dashed line and no end point
```
**Example**  
```js
dashedLine(50, 125, 352.5, 125, 10, 5);
// expected outcome: straight dashed line and an end dash
```
**Example**  
```js
dashedLine(50, 150, 352.5, 150, 10, 5, false);
// expected outcome: straight dashed line and no end dash
```
<a name="module_Shape..donut"></a>

### Shape~donut(x, y, majorDiameter, minorDiameter)
Draws a donut.

**Kind**: inner method of [<code>Shape</code>](#module_Shape)  
**Link**: https://www.khanacademy.org/cs/-/4693526445719552  

| Param | Type | Description |
| --- | --- | --- |
| x | <code>number</code> | x-coordinate of the donut |
| y | <code>number</code> | y-coordinate of the donut |
| majorDiameter | <code>number</code> | Diameter of outer circle |
| minorDiameter | <code>number</code> | Diameter of inner circle |

**Example**  
```js
donut(100, 100, 100, 50);
```
<a name="module_Shape..dottedEdge"></a>

### Shape~dottedEdge(x, y, length, [angle], [spacing], [endPoint])
If `endPoint` is true, a point will be drawn at the end point. Use the `smooth`
function to prevent jagged points.

**Kind**: inner method of [<code>Shape</code>](#module_Shape)  
**Summary**: Draws a dotted line of a given length and at a given angle.  
**See**

- [dashedEdge](dashedEdge)
- [edge](edge)


| Param | Type | Default | Description |
| --- | --- | --- | --- |
| x | <code>number</code> |  | x-coordinate of the start point |
| y | <code>number</code> |  | y-coordinate of the start point |
| length | <code>number</code> |  | length of line |
| [angle] | <code>number</code> | <code>0</code> | angle of line |
| [spacing] | <code>number</code> | <code>10</code> | gap between points |
| [endPoint] | <code>boolean</code> | <code>true</code> | draw point at end point |

**Example**  
```js
strokeWeight(4);
dottedEdge(50, 50, 300, 0);
// expected outcome: straight dotted edge
```
**Example**  
```js
dottedEdge(50, 75, 300, 0, 14);
// expected outcome: straight dotted edge with spacing of 14
```
**Example**  
```js
dottedEdge(50, 100, 300, 0, 14, false);
// expected outcome: straight dotted edge with spacing of 14 and no end point
```
<a name="module_Shape..dottedLine"></a>

### Shape~dottedLine(x1, y1, x2, y2, [spacing], [endPoint])
If `endPoint` is true, a point will be drawn at (x2, y2). Use the `smooth`
function to prevent jagged points.

**Kind**: inner method of [<code>Shape</code>](#module_Shape)  
**Summary**: Draws a dotted line.  
**See**: [dashedLine](dashedLine)  

| Param | Type | Default | Description |
| --- | --- | --- | --- |
| x1 | <code>number</code> |  | x-coordinate of the start point |
| y1 | <code>number</code> |  | y-coordinate of the start point |
| x2 | <code>number</code> |  | x-coordinate of the end point |
| y2 | <code>number</code> |  | y-coordinate of the end point |
| [spacing] | <code>number</code> | <code>10</code> | gap between points |
| [endPoint] | <code>boolean</code> | <code>true</code> | draw point at end point |

**Example**  
```js
strokeWeight(4);
dottedLine(50, 50, 350, 50);
// expected outcome: straight dotted line
```
**Example**  
```js
dottedLine(50, 75, 350, 75, 14);
// expected outcome: straight dotted line with spacing of 14
```
**Example**  
```js
dottedLine(50, 100, 350, 100, 14, false);
// expected outcome: straight dotted line with spacing of 14 and no end point
```
<a name="module_Shape..drawShape"></a>

### Shape~drawShape(fn, [close], [mode])
Alias for `beginShape()`/`endShape()`.

**Kind**: inner method of [<code>Shape</code>](#module_Shape)  

| Param | Type | Description |
| --- | --- | --- |
| fn | <code>function</code> | Shape function |
| [close] | <code>CLOSE</code> \| <code>boolean</code> | Whether to close the shape |
| [mode] | <code>POINTS</code> \| <code>LINES</code> \| <code>TRIANGLES</code> \| <code>TRIANGLE\_FAN</code> \| <code>TRIANGLE\_STRIP</code> \| <code>QUADS</code> \| <code>QUAD\_STRIP</code> | Shape mode |

**Example**  
```js
drawShape(function() {
    vertex(100, 100);
    vertex(200, 100);
    vertex(200, 200);
    vertex(100, 200);
}, CLOSE);
// expected outcome: square
```
**Example**  
```js
strokeWeight(5);
drawShape(function() {
    vertex(100, 100);
    vertex(200, 100);
    vertex(200, 200);
    vertex(100, 200);
}, false, POINTS);
// expected outcome: points in a square formation
```
<a name="module_Shape..edge"></a>

### Shape~edge(x, y, length, [angle])
Draws a line of a given length and at a given angle.

**Kind**: inner method of [<code>Shape</code>](#module_Shape)  

| Param | Type | Default | Description |
| --- | --- | --- | --- |
| x | <code>number</code> |  | x-coordinate of start point |
| y | <code>number</code> |  | y-coordinate of start point |
| length | <code>number</code> |  | length of line |
| [angle] | <code>number</code> | <code>0</code> | rotation of line |

**Example**  
```js
angleMode = 'degrees';
edge(50, 50, 300, 0);
// expected outcome: horizontal line of length 300
```
**Example**  
```js
edge(50, 75, 100, 45);
// expected outcome: line of length 100 rotated 45 degrees
```
**Example**  
```js
angleMode = 'radians';
edge(200, 75, 100, PI / 4);
// expected outcome: line of length 100 rotated 45 degrees
```
<a name="module_Shape..heart"></a>

### Shape~heart(x, y, radius)
Draws a heart.

**Kind**: inner method of [<code>Shape</code>](#module_Shape)  
**Link**: https://www.khanacademy.org/cs/-/2085250861  

| Param | Type | Description |
| --- | --- | --- |
| x | <code>number</code> | x-coordinate of the heart |
| y | <code>number</code> | y-coordinate of the heart |
| radius | <code>number</code> |  |

**Example**  
```js
heart(100, 100, 50);
```
<a name="module_Shape..parallelogram"></a>

### Shape~parallelogram(ax, ay, bx, by, cx, cy)
Draws a parallelogram.

**Kind**: inner method of [<code>Shape</code>](#module_Shape)  
**Link**: https://www.khanacademy.org/cs/-/4747962019348480  
**See**: [rhombus](rhombus)  

| Param | Type | Description |
| --- | --- | --- |
| ax | <code>number</code> | x-coordinate of the first vertex |
| ay | <code>number</code> | y-coordinate of the first vertex |
| bx | <code>number</code> | x-coordinate of the second vertex |
| by | <code>number</code> | y-coordinate of the second vertex |
| cx | <code>number</code> | x-coordinate of the third vertex |
| cy | <code>number</code> | y-coordinate of the third vertex |

**Example**  
```js
parallelogram(50, 50, 200, 50, 100, 100);
```
<a name="module_Shape..polygon"></a>

### Shape~polygon(x, y, sides, radius, [rotation])
Draws a polygon with _n_ sides.

**Kind**: inner method of [<code>Shape</code>](#module_Shape)  
**Link**: https://www.khanacademy.org/cs/-/1304459398  

| Param | Type | Default | Description |
| --- | --- | --- | --- |
| x | <code>number</code> |  | x-coordinate of polygon's circumcircle |
| y | <code>number</code> |  | y-coordinate of polygon's circumcircle |
| sides | <code>number</code> |  | Number of sides |
| radius | <code>number</code> |  | Radius of circumcircle |
| [rotation] | <code>number</code> | <code>0</code> | Rotation of polygon in degrees or radians |

**Example**  
```js
polygon(100, 100, 5, 100);
```
**Example**  
```js
polygon(100, 100, 5, 100, 180);

// Alternative method
angleMode = 'radians';
polygon(100, 100, 5, 100, PI);
```
<a name="module_Shape..rectangle"></a>

### Shape~rectangle(x, y, width, height, [tl], [tr], [br], [bl])
The rectangle will have a default corner radius of 0, if one argument is
provided all corners are set to match that radius. If two arguments are
provided, the top two corners' radius is set to the first parameter and the
bottom two, the second. If three arguments are provided, the last
argument--bottom-left corner--is defaulted to 0. If all four radius arguments
are provided each corner will be set to it's corresponding parameter.

**Kind**: inner method of [<code>Shape</code>](#module_Shape)  
**Summary**: Alias for `rect` with smart radius parameter defaults.  
**See**: [square](square)  

| Param | Type | Default | Description |
| --- | --- | --- | --- |
| x | <code>number</code> |  | x-coordinate of the rectangle |
| y | <code>number</code> |  | y-coordinate of the rectangle |
| width | <code>number</code> |  | width of the rectangle |
| height | <code>number</code> |  | height of the rectangle |
| [tl] | <code>number</code> | <code>0</code> | radius of top-left corner |
| [tr] | <code>number</code> | <code>0</code> | radius of top-right corner |
| [br] | <code>number</code> | <code>0</code> | radius of bottom-right corner |
| [bl] | <code>number</code> | <code>0</code> | radius of bottom-left corner |

**Example**  
```js
rectangle(50, 50, 100, 50);
// expected outcome: Rectangle with side lengths 100 and 50
```
**Example**  
```js
rectangle(150, 50, 100, 50, 10);
// expected outcome: Rectangle with radius 10 for all corners
```
**Example**  
```js
rectangle(250, 50, 100, 50, 10, 0);
// expected outcome: Rectangle with radius 10 for top corners
```
**Example**  
```js
rectangle(50, 150, 100, 50, 10, 10, 10); 
// expected outcome: Rectangle with radius 10 for all but bottom-left corner
```
**Example**  
```js
rectangle(150, 150, 100, 50, 10, 10, 0, 10);
// expected outcome: Rectangle with radius 10 for all but bottom-right corner
```
<a name="module_Shape..rhombus"></a>

### Shape~rhombus(ax, ay, bx, by, cx, cy)
Draws a rhombus.

**Kind**: inner method of [<code>Shape</code>](#module_Shape)  
**Link**: https://khanacademy.org/cs/-/4747962019348480  
**See**: [parallelogram](parallelogram)  

| Param | Type | Description |
| --- | --- | --- |
| ax | <code>number</code> | x-coordinate of the first vertex |
| ay | <code>number</code> | y-coordinate of the first vertex |
| bx | <code>number</code> | x-coordinate of the second vertex |
| by | <code>number</code> | y-coordinate of the second vertex |
| cx | <code>number</code> | x-coordinate of the third vertex |
| cy | <code>number</code> | y-coordinate of the third vertex |

**Example**  
```js
rhombus(50, 100, 100, 50, 100, 100);
```
<a name="module_Shape..square"></a>

### Shape~square(x, y, side, [tl], [tr], [br], [bl])
The square will have a default corner radius of 0, if one argument is
provided all corners are set to match that radius. If two arguments are
provided, the top two corners' radius is set to the first parameter and the
bottom two, the second. If three arguments are provided, the last
argument--bottom-left corner--is defaulted to 0. If all four radius arguments
are provided each corner will be set to it's corresponding parameter.

**Kind**: inner method of [<code>Shape</code>](#module_Shape)  
**Summary**: Alias for `rect` with smart radius parameter defaults and one `side`
parameter.  
**See**: [rectangle](rectangle)  

| Param | Type | Default | Description |
| --- | --- | --- | --- |
| x | <code>number</code> |  | x-coordinate of the square |
| y | <code>number</code> |  | y-coordinate of the square |
| side | <code>number</code> |  | side length of the square |
| [tl] | <code>number</code> | <code>0</code> | radius of top-left corner |
| [tr] | <code>number</code> | <code>0</code> | radius of top-right corner |
| [br] | <code>number</code> | <code>0</code> | radius of bottom-right corner |
| [bl] | <code>number</code> | <code>0</code> | radius of bottom-left corner |

**Example**  
```js
square(50, 50, 50);
// expected outcome: Square with side length 50
```
**Example**  
```js
square(150, 50, 50, 10);
// expected outcome: Square with radius 10 for all corners
```
**Example**  
```js
square(250, 50, 50, 10, 0);
// expected outcome: Square with radius 10 for top corners
```
**Example**  
```js
square(50, 150, 50, 10, 10, 10);
// expected outcome: Square with radius 10 for all but bottom-left corner
```
**Example**  
```js
square(150, 150, 50, 10, 10, 0, 10);
// expected outcome: Square with radius 10 for all but bottom-right corner
```
<a name="module_Shape..star"></a>

### Shape~star(x, y, externalRadius, [spikes], [rotation])
Draws a star with _n_ spikes.

**Kind**: inner method of [<code>Shape</code>](#module_Shape)  
**Link**: https://www.khanacademy.org/cs/-/1171581918  

| Param | Type | Default | Description |
| --- | --- | --- | --- |
| x | <code>number</code> |  | x-coordinate of star |
| y | <code>number</code> |  | y-coordinate of star |
| externalRadius | <code>number</code> |  | External radius |
| [spikes] | <code>number</code> | <code>5</code> | Number of spikes |
| [rotation] | <code>number</code> | <code>0</code> | Rotation of star in degrees or radians |

**Example**  
```js
star(100, 100, 50);
```
**Example**  
```js
star(100, 100, 50, 7, 10);
```
<a name="module_Shape..trapezoid"></a>

### Shape~trapezoid(x, y, height, topBase, bottomBase)
Draws a trapezoid.

**Kind**: inner method of [<code>Shape</code>](#module_Shape)  

| Param | Type | Description |
| --- | --- | --- |
| x | <code>number</code> | x-coordinate of trapezoid |
| y | <code>number</code> | y-coordinate of trapezoid |
| height | <code>number</code> | height of trapezoid |
| topBase | <code>number</code> | width of top base |
| bottomBase | <code>number</code> | width of bottom base |

**Example**  
```js
trapezoid(100, 100, 100, 150, 200);
// expected outcome: trapezoid 
```
<a name="module_External"></a>

## External

* [External](#module_External)
    * [~CANVAS](#module_External..CANVAS)
    * [~CANVAS_LOG](#module_External..CANVAS_LOG)
    * [~supportsTouchEvents()](#module_External..supportsTouchEvents) ⇒ <code>boolean</code>
    * [~getSelectedText()](#module_External..getSelectedText) ⇒ <code>string</code>
    * [~preventScroll()](#module_External..preventScroll)
    * [~allowScroll()](#module_External..allowScroll)
    * [~forceAllowScroll()](#module_External..forceAllowScroll)
    * [~requestPointerLock()](#module_External..requestPointerLock)
    * [~exitPointerLock()](#module_External..exitPointerLock)
    * [~resizeLog(height)](#module_External..resizeLog)
    * [~closeLog()](#module_External..closeLog)
    * [~detectDeviceType()](#module_External..detectDeviceType) ⇒ <code>string</code>
    * [~clearElements()](#module_External..clearElements)
    * [~copyToClipboard(str)](#module_External..copyToClipboard)
    * [~detectLanguage()](#module_External..detectLanguage) ⇒ <code>string</code>
    * [~allowBannedProperties()](#module_External..allowBannedProperties)
    * [~disableLoopProtector()](#module_External..disableLoopProtector)
    * [~drawElement([el], [settings])](#module_External..drawElement) ⇒ <code>string</code>
    * [~escapeHTML(str)](#module_External..escapeHTML) ⇒ <code>string</code>
    * [~isBrowserTabFocused()](#module_External..isBrowserTabFocused) ⇒ <code>boolean</code>
    * [~isSessionStorageEnabled()](#module_External..isSessionStorageEnabled) ⇒ <code>boolean</code>
    * [~prefersDarkColorScheme()](#module_External..prefersDarkColorScheme) ⇒ <code>boolean</code>
    * [~isLocalStorageEnabled()](#module_External..isLocalStorageEnabled) ⇒ <code>boolean</code>
    * [~prefersLightColorScheme()](#module_External..prefersLightColorScheme) ⇒ <code>boolean</code>
    * [~printMD(data)](#module_External..printMD)
    * [~printHTML(data)](#module_External..printHTML)
    * [~unescapeHTML(str)](#module_External..unescapeHTML) ⇒ <code>string</code>
    * [~removeElement(id)](#module_External..removeElement)

<a name="module_External..CANVAS"></a>

### External~CANVAS
Canvas jQuery selector.

**Kind**: inner property of [<code>External</code>](#module_External)  
**Example**  
```js
// Log canvas element style to browser console
console.log($(CANVAS).attr('style)');
```
<a name="module_External..CANVAS_LOG"></a>

### External~CANVAS\_LOG
Canvas log jQuery selector.

**Kind**: inner property of [<code>External</code>](#module_External)  
**Example**  
```js
// Log canvas log text to browser console
console.log($(CANVAS_LOG).text());
```
<a name="module_External..supportsTouchEvents"></a>

### External~supportsTouchEvents() ⇒ <code>boolean</code>
Checks if touch events are supported.

**Kind**: inner method of [<code>External</code>](#module_External)  
**Link**: https://www.30secondsofcode.org/js/s/supports-touch-events  
**See**: [detectDeviceType](detectDeviceType)  
<a name="module_External..getSelectedText"></a>

### External~getSelectedText() ⇒ <code>string</code>
Gets the currently selected text in the canvas.

**Kind**: inner method of [<code>External</code>](#module_External)  
**Link**: https://www.30secondsofcode.org/js/s/get-selected-text  
**See**: [drawElement](drawElement)  
<a name="module_External..preventScroll"></a>

### External~preventScroll()
Prevents page from scrolling when mouse is over canvas.

**Kind**: inner method of [<code>External</code>](#module_External)  
**See**

- [allowScroll](allowScroll)
- [forceAllowScroll](forceAllowScroll)

<a name="module_External..allowScroll"></a>

### External~allowScroll()
Allows page scrolling when mouse is over canvas.

**Kind**: inner method of [<code>External</code>](#module_External)  
**See**

- [forceAllowScroll](forceAllowScroll)
- [preventScroll](preventScroll)

<a name="module_External..forceAllowScroll"></a>

### External~forceAllowScroll()
`allowScroll` only removes the event handler that prevents the page from
being scrolled, however if the program is editted or restarted this is no
longer possible.

This function is not intended for production use.

**Kind**: inner method of [<code>External</code>](#module_External)  
**Summary**: Removes all 'wheel' event handlers attached to the canvas.  
**See**

- [allowScroll](allowScroll)
- [preventScroll](preventScroll)

<a name="module_External..requestPointerLock"></a>

### External~requestPointerLock()
Locks pointer to canvas.

**Kind**: inner method of [<code>External</code>](#module_External)  
**See**: [exitPointerLock](exitPointerLock)  
<a name="module_External..exitPointerLock"></a>

### External~exitPointerLock()
Releases pointer.

**Kind**: inner method of [<code>External</code>](#module_External)  
**See**: [requestPointerLock](requestPointerLock)  
<a name="module_External..resizeLog"></a>

### External~resizeLog(height)
Resizes the canvas log.

**Kind**: inner method of [<code>External</code>](#module_External)  

| Param | Type |
| --- | --- |
| height | <code>number</code> | 

<a name="module_External..closeLog"></a>

### External~closeLog()
Closes the canvas log

**Kind**: inner method of [<code>External</code>](#module_External)  
<a name="module_External..detectDeviceType"></a>

### External~detectDeviceType() ⇒ <code>string</code>
Detects whether the page is being viewed on a mobile device or a desktop.

**Kind**: inner method of [<code>External</code>](#module_External)  
**Returns**: <code>string</code> - 'Mobile' or 'Desktop'  
**Link**: https://www.30secondsofcode.org/js/s/detect-device-type  
**Example**  
```js
println(detectDeviceType());
// expected outcome: 'Mobile' or 'Desktop'
```
<a name="module_External..clearElements"></a>

### External~clearElements()
Deletes all HTML elements from the canvas.

**Kind**: inner method of [<code>External</code>](#module_External)  
**See**

- [deleteElement](deleteElement)
- [drawElement](drawElement)

<a name="module_External..copyToClipboard"></a>

### External~copyToClipboard(str)
Copies a string to the clipboard.

**Kind**: inner method of [<code>External</code>](#module_External)  
**Link**: https://www.30secondsofcode.org/js/s/copy-to-clipboard  

| Param | Type | Description |
| --- | --- | --- |
| str | <code>string</code> | String to be copied |

**Example**  
```js
copyToClipboard('Hello World');
// expected outcome: 'Hello World' copied to clipboard
```
<a name="module_External..detectLanguage"></a>

### External~detectLanguage() ⇒ <code>string</code>
Detects the preferred language of the current user.

**Kind**: inner method of [<code>External</code>](#module_External)  
**Returns**: <code>string</code> - Preferred language as a [language tag](https://en.wikipedia.org/wiki/IETF_language_tag)  
**Link**: https://www.30secondsofcode.org/js/s/detect-language  
**Example**  
```js
println(detectLanguage());
// expected outcome: Language tag
```
<a name="module_External..allowBannedProperties"></a>

### External~allowBannedProperties()
This function is not intended for production use. The program will be
restarted for changes to take effect.

**Kind**: inner method of [<code>External</code>](#module_External)  
**Summary**: Disables BabyHint's banned properties.  
**Example**  
```js
document;
// expected error: 'document is a reserved word.'

// 1. Comment out the banned properties
// document;
allowBannedProperties();

// 2. Uncomment the banned properties
document;
// no expected error
```
<a name="module_External..disableLoopProtector"></a>

### External~disableLoopProtector()
The program will be restarted for changes to take effect.

**Kind**: inner method of [<code>External</code>](#module_External)  
**Summary**: Disables Khan Academy's loop protector.  
<a name="module_External..drawElement"></a>

### External~drawElement([el], [settings]) ⇒ <code>string</code>
If no jQuery object is provided an empty `<div>` element is created that
contains HTML provided in the `data` parameter.

By default, elements are interactive, meaning they block canvas interaction
directly under them. Set the `interactive` settings to `false` to allow for
click-through canvas interaction instead.

**Kind**: inner method of [<code>External</code>](#module_External)  
**Summary**: Creates an HTML element and "draws" it on top of the canvas.  
**Returns**: <code>string</code> - id  
**See**

- [removeElement](removeElement)
- [clearElements](clearElements)


| Param | Type | Default | Description |
| --- | --- | --- | --- |
| [el] | <code>jQuery</code> |  | jQuery object |
| [settings] | <code>Object</code> |  |  |
| [settings.data] | <code>string</code> |  | HTML |
| [settings.id] | <code>string</code> |  | HTML id |
| [settings.x] | <code>number</code> | <code>0</code> | x-coordinate of the element |
| [settings.y] | <code>number</code> | <code>0</code> | y-coordinate of the element |
| [settings.width] | <code>number</code> | <code>&#x27;max-content&#x27;</code> | width of element |
| [settings.height] | <code>number</code> | <code>&#x27;max-content&#x27;</code> | height of element |
| [settings.interactive] | <code>boolean</code> | <code>true</code> |  |
| [settings.css] | <code>Object</code> |  |  |

**Example**  
```js
const el = $('<p>', {
    text: 'Hello World'
});
drawElement(el);
// expected outcome: 'Hello World' element drawn at the top-left corner
```
**Example**  
```js
const el = $('<p>', {
    text: 'Hello World'
});
drawElement(el, {
    x: 100,
    y: 100
});
// expected outcome: 'Hello World' element drawn at (100, 100)
```
**Example**  
```js
drawElement({
    data: '<p>Hello World</p>',
    x: 100,
    y: 100
});
// expected outcome: 'Hello World' element drawn at (100, 100)
```
**Example**  
```js
const el = $('<p>', {
    text: 'Hello World',
    css: { color: 'red' }
});
drawElement(el);
// expected outcome: 'Hello World' element drawn at the top-left corner in red
```
**Example**  
```js
drawElement({
    data: '<p>Hello World</p>',
    css: { color: 'red' }
});
// expected outcome: 'Hello World' element drawn at the top-left corner in red
```
<a name="module_External..escapeHTML"></a>

### External~escapeHTML(str) ⇒ <code>string</code>
Escapes a string for use in HTML.

**Kind**: inner method of [<code>External</code>](#module_External)  
**Returns**: <code>string</code> - escaped HTML  
**Link**: https://www.30secondsofcode.org/js/s/escape-html  

| Param | Type |
| --- | --- |
| str | <code>string</code> | 

**Example**  
```js
const str = '<a href="#">Hello world</a>';
println(escapeHTML(str));
// expected output: '&lt;a href=&quot;#&quot;&gt;Hello world&lt;/a&gt;'
```
<a name="module_External..isBrowserTabFocused"></a>

### External~isBrowserTabFocused() ⇒ <code>boolean</code>
Checks if the browser tab of the page is focused.

**Kind**: inner method of [<code>External</code>](#module_External)  
**Link**: https://www.30secondsofcode.org/js/s/is-browser-tab-focused  
<a name="module_External..isSessionStorageEnabled"></a>

### External~isSessionStorageEnabled() ⇒ <code>boolean</code>
Checks if [Session Storage]{https://developer.mozilla.org/en-US/docs/Web/API/Window/sessionStorage} is enabled.

**Kind**: inner method of [<code>External</code>](#module_External)  
**Link**: https://www.30secondsofcode.org/js/s/is-session-storage-enabled  
<a name="module_External..prefersDarkColorScheme"></a>

### External~prefersDarkColorScheme() ⇒ <code>boolean</code>
Checks if the user color scheme preference is dark.

**Kind**: inner method of [<code>External</code>](#module_External)  
**Link**: https://www.30secondsofcode.org/js/s/prefers-dark-color-scheme  
**See**: [prefersLightColorScheme](prefersLightColorScheme)  
<a name="module_External..isLocalStorageEnabled"></a>

### External~isLocalStorageEnabled() ⇒ <code>boolean</code>
Checks if [Local Storage]{https://developer.mozilla.org/en-US/docs/Web/API/Window/localStorage} is enabled.

**Kind**: inner method of [<code>External</code>](#module_External)  
**Link**: https://www.30secondsofcode.org/js/s/is-local-storage-enabled  
<a name="module_External..prefersLightColorScheme"></a>

### External~prefersLightColorScheme() ⇒ <code>boolean</code>
Complementory function of `prefersDarkColorScheme`.

**Kind**: inner method of [<code>External</code>](#module_External)  
**Link**: https://www.30secondsofcode.org/js/s/prefers-light-color-scheme  
**See**: [prefersDarkColorScheme](prefersDarkColorScheme)  
<a name="module_External..printMD"></a>

### External~printMD(data)
Markdown features are limited to bold, italics and hyperlinks. Links must be
opened while holding the CTRL key.

**Kind**: inner method of [<code>External</code>](#module_External)  
**Summary**: Prints markdown to canvas log.  
**See**: [printHTML](printHTML)  

| Param | Type | Description |
| --- | --- | --- |
| data | <code>string</code> | Text to be printed to canvas log |

**Example**  
```js
printMD('*bold*');
// expected outcome: bold text
```
**Example**  
```js
printMD('_italic_');
// expected oucome: italic test
```
**Example**  
```js
printMD('[link](https://khanacademy.org)');
// expected oucome: hyperlink to Khan Academy
```
<a name="module_External..printHTML"></a>

### External~printHTML(data)
Links must be opened while holding the CTRL key.

**Kind**: inner method of [<code>External</code>](#module_External)  
**Summary**: Prints HTML to canvas log.  
**See**: [printMD](printMD)  

| Param | Type | Description |
| --- | --- | --- |
| data | <code>string</code> | Text to be printed to canvas log |

**Example**  
```js
printHTML('<marquee>Hello World!</marquee>');
```
<a name="module_External..unescapeHTML"></a>

### External~unescapeHTML(str) ⇒ <code>string</code>
Unescapes an escaped HTML string.

**Kind**: inner method of [<code>External</code>](#module_External)  
**Returns**: <code>string</code> - unescaped HTML  
**Link**: https://www.30secondsofcode.org/js/s/unescape-html  

| Param | Type | Description |
| --- | --- | --- |
| str | <code>string</code> | escaped HTML |

**Example**  
```js
const str = '&lt;a href=&quot;#&quot;&gt;Hello world&lt;/a&gt;';
println(unescapeHTML(str));
// expected output: '<a href="#">Hello world</a>'
```
<a name="module_External..removeElement"></a>

### External~removeElement(id)
Remove element from canvas.

**Kind**: inner method of [<code>External</code>](#module_External)  
**See**

- [clearElements](clearElements)
- [drawElement](drawElement)


| Param | Type | Description |
| --- | --- | --- |
| id | <code>string</code> | HTML id attribute |

**Example**  
```js
drawElement({
    data: '<h1>Hello World</h1>',
    id: 'hello-world',
    x: 100,
    y: 100
});
removeElement('hello-world');
// expected outcome: removed element
```
**Example**  
```js
const el = drawElement({
    data: '<h1>Hello World</h1>',
    x: 100,
    y: 100
});
removeElement(el);
// expected outcome: removed element
```
<a name="WIDTH"></a>

## WIDTH
Alias for `width`.

**Kind**: global variable  
<a name="HEIGHT"></a>

## HEIGHT
Alias for `height`.

**Kind**: global variable  
<a name="HALF_WIDTH"></a>

## HALF\_WIDTH
Alias for `WIDTH / 2`.

**Kind**: global variable  
<a name="HALF_HEIGHT"></a>

## HALF\_HEIGHT
Alias for `HEIGHT / 2`.

**Kind**: global variable  
<a name="clearLogs"></a>

## clearLogs()
Alias for `_clearLogs()`.

**Kind**: global function  
**Example**  
```js
println('Hello World');
clearLogs();
// expected outcome: blank canvas console
```
<a name="noop"></a>

## noop()
Literally does nothing. Useful as the default for optional callback arguments.

**Kind**: global function  
**Example**  
```js
// Prevents an error if an unneeded method is called
Element.init = noop;
```
<a name="restart"></a>

## restart()
Alias for `Program.restart()`

**Kind**: global function  
<a name="attempt"></a>

## attempt(fn, ...args)
Attempts to invoke a function with the provided arguments, returning either
the result or an error.

**Kind**: global function  
**Link**: https://www.30secondsofcode.org/js/s/attempt  

| Param | Type | Description |
| --- | --- | --- |
| fn |  | Function to attempt. |
| ...args | <code>\*</code> | Functions arguments. |

<a name="chainAsync"></a>

## chainAsync(fns)
Calls multiple functions asynchronously.

**Kind**: global function  
**Link**: https://www.30secondsofcode.org/js/s/chain-async  

| Param | Type | Description |
| --- | --- | --- |
| fns | <code>Array</code> | Array containing functions to call |

**Example**  
```js
let array;
chainAsync([
    function(next) {
        console.log('Generating array...');
        array = [];
        for (let i = 0; i < 10000; i++) {
            array.push(Math.random(0, 100));
        }
        next();
    }, function(next) {
        console.log('Sorting array...');
        array.sort();
        next();
    }, function() {
        console.log(array);
    }
]);
```
<a name="clean"></a>

## clean(fn) ⇒ <code>function</code>
Khan Academy adds a few lines of code to every function created to prevent
the webpage from freezing. This can be a hinderance when running more
resource-intensive code.

**Kind**: global function  
**Summary**: Removes Khan Academy's loop protection code from functions.  
**Returns**: <code>function</code> - Cleaned function.  
**Link**: https://khanacademy.org/cs/-/5594326276014080  

| Param | Type | Description |
| --- | --- | --- |
| fn | <code>function</code> | Function to be cleaned |

**Example**  
```js
const drawEllipses = function() {
    for (let i = 0; i < 1e4; i++) {
        ellipse(Math.random(0, width), Math.random(0, height), 10, 10);
    }
};
// possible error: 'A for loop is taking too long to run.'
```
**Example**  
```js
const drawEllipses = clean(function() {
    for (let i = 0; i < 1e4; i++) {
        ellipse(Math.random(0, width), Math.random(0, height), 10, 10);
    }
});
```
<a name="complement"></a>

## complement(fn) ⇒ <code>function</code>
Returns a function that is the
[negation](https://en.wikipedia.org/wiki/Negation) of the given
function

**Kind**: global function  
**Returns**: <code>function</code> - Complement function  
**Link**: https://www.30secondsofcode.org/js/s/complement  

| Param | Type | Description |
| --- | --- | --- |
| fn | <code>function</code> | Given function |

**Example**  
```js
const isEven = function(num) {
    return num % 2 === 0;
};
const isOdd = complement(isEven);
```
<a name="generateID"></a>

## generateID([length]) ⇒ <code>string</code>
Generates an ID.

**Kind**: global function  
**See**: [generateUUID](#generateUUID)  

| Param | Type | Default |
| --- | --- | --- |
| [length] | <code>number</code> | <code>8</code> | 

<a name="generateUUID"></a>

## generateUUID() ⇒ <code>string</code>
Generates a
[UUID](https://en.wikipedia.org/wiki/Universally_unique_identifier).

**Kind**: global function  
**See**: [generateID](#generateID)  
<a name="getColonTime"></a>

## getColonTime() ⇒ <code>string</code>
Returns a string of the form `HH:MM:SS`.

**Kind**: global function  
**Returns**: <code>string</code> - Formatted time  
**Link**: https://www.30secondsofcode.org/js/s/get-colon-time-from-date  
**Example**  
```js
println(getColorTime());
// expected outcome: Time in the form of `HH:MM:SS`
```
<a name="inherit"></a>

## inherit(subClass, superClass)
Efficiently inherits properties from the parent class to the child class.

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| subClass | <code>function</code> | Class to be inherited to |
| superClass | <code>function</code> | Class to inherit from |

**Example**  
```js
const Element = function(x, y, w, h) {
    this.x = x;
    this.y = y;
    this.w = w;
    this.h = h;
};
Element.prototype.draw = function() {
    rect(this.x, this.y, this.w, this.h);
};
const Button = function(x, y, w, h) {
    Element.call(this, x, y, w, h);
};
inherit(Button, Element);

let b = new Button(100, 100, 150, 50);
b.draw();
// expected outcome: rectangle with arguments (100, 100, 150, 50)
```
<a name="isEmptyFunction"></a>

## isEmptyFunction(fn)
Checks if function is empty. Does not work for
[arrow function expressions](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Functions/Arrow_functions).

**Kind**: global function  
**See**: [noop](#noop)  

| Param | Type |
| --- | --- |
| fn | <code>function</code> | 

**Example**  
```js
const fn = function () {};
println(isEmptyFunction(fn));
// expected output: true
```
**Example**  
```js
function fn() {};
println(isEmptyFunction(fn));
// expected output: true
```
**Example**  
```js
const fn = noop;
println(isEmptyFunction(fn));
// expected output: true
```
<a name="isFont"></a>

## isFont(obj)
Checks if object is a Khan Academy font object.

**Kind**: global function  
**See**: [font](font)  

| Param | Type |
| --- | --- |
| obj | <code>Object</code> | 

**Example**  
```js
let f = createFont('Arial');
println(isFont(f));
// expected output: true 
```
**Example**  
```js
let f = font('monospace');
println(isFont(f));
// expected output: true
```
<a name="isImage"></a>

## isImage(obj)
Checks if object is a Khan Academy image object.

**Kind**: global function  

| Param | Type |
| --- | --- |
| obj | <code>Object</code> | 

**Example**  
```js
let i = getImage("avatars/leaf-green");
println(isImage(i));
// expected output: true
```
<a name="isSound"></a>

## isSound(obj)
Checks if object is a Khan Academy sound object.

**Kind**: global function  

| Param | Type |
| --- | --- |
| obj | <code>Object</code> | 

**Example**  
```js
let s = getSound("retro/boom1");
println(isSound(s));
// expected output: true
```
<a name="mostPerformant"></a>

## mostPerformant(fns, [iterations]) ⇒ <code>Array</code>
The functions will be called _n_ number of times. Their times will be how
long they took to run _n_ number of times. The more iterations, the more
accurate the result.

Running resource-intensive function may result in an infinite loop error.
This can be can bypassed using the [clean](#clean) function.

**Kind**: global function  
**Summary**: Calculates fastest function in terms of iterations.  
**Returns**: <code>Array</code> - Index of function which performed fastest  
**Link**: https://www.30secondsofcode.org/js/s/most-performant  

| Param | Type | Default | Description |
| --- | --- | --- | --- |
| fns | <code>Array</code> |  | Functions to be compared |
| [iterations] | <code>number</code> | <code>1e4</code> | Number of times function should be called |

**Example**  
```js
const testees = {
    'debug': debug,
    'console.log': console.log
};
const result = mostPerformant(Object.values(testees));
console.log(Object.keys(testees)[result] + ' performed faster.');
// possible output: 'console.log performed faster.'
```
<a name="pop"></a>

## pop()
Equivalent to using
[popMatrix](http://processingjs.org/reference/popMatrix_/) and
[popStyle](http://processingjs.org/reference/popStyle_/).

**Kind**: global function  
**See**: [push](#push)  
**Example**  
```js
push();
stroke(WHITE);
rotate(90);
rect(10, 10, 15, 15);
pop();
// This rectangle will not display the stroke or rotation
rect(10, 10, 15, 15);
```
<a name="printf"></a>

## printf(assertion, arguments)
Prints formatted string to canvas console.

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| assertion | <code>string</code> | String with format |
| arguments | <code>\*</code> | Arguments |

**Example**  
```js
printf('Hello %', 'World');
// expected output: 'Hello World'
```
**Example**  
```js
// To use the literal '%' character use double backslashes (\\)
printf('% \\% %', 'A', 'B');
// expected output: 'A % B'
```
<a name="push"></a>

## push()
Equivalent to using
[pushMatrix](http://processingjs.org/reference/pushMatrix_/) and
[pushStyle](http://processingjs.org/reference/pushStyle_/).

**Kind**: global function  
**See**: [pop](#pop)  
**Example**  
```js
push();
stroke(WHITE);
rotate(90);
rect(10, 10, 15, 15);
pop();
// This rectangle will not display the stroke or rotation
rect(10, 10, 15, 15);
```
<a name="randomInt"></a>

## randomInt([min], max) ⇒ <code>number</code>
Generates a random integer in a given range.

**Kind**: global function  
**Returns**: <code>number</code> - Generated integer  

| Param | Type | Default | Description |
| --- | --- | --- | --- |
| [min] | <code>number</code> | <code>0</code> | Minimum value |
| max | <code>number</code> |  | Maximum value |

**Example**  
```js
printf('Random integer between 1 and 5 (inclusive): %', randomInt(1, 5));
```
**Example**  
```js
printf('Random integer between 0 and 5 (inclusive): %', randomInt(5));
```
<a name="showGraphics"></a>

## showGraphics(x, y, width, height, fn, [renderer])
Shows image of graphics created with `createGraphics`.

**Kind**: global function  

| Param | Type | Default | Description |
| --- | --- | --- | --- |
| x | <code>number</code> |  | x-coordinate of image |
| y | <code>number</code> |  | y-coordinate of image |
| width | <code>number</code> |  | width of image |
| height | <code>number</code> |  | height of image |
| fn | <code>function</code> |  | draw code |
| [renderer] | <code>P2D</code> \| <code>P3D</code> | <code>P2D</code> |  |

**Example**  
```js
showGraphics(100, 100, 100, 100, function() {
    this.background(BLACK);
    this.fill(RED);
    this.rect(25, 25, 50, 50);
});
// expected outcome: red square embedded in black square
```
<a name="timeTaken"></a>

## timeTaken(callback, [id])
Measures the time it takes for a function to execute and logs to browser
console.

**Kind**: global function  
**Link**: https://www.30secondsofcode.org/js/s/time-taken  

| Param | Type | Description |
| --- | --- | --- |
| callback | <code>function</code> | Function to be measured |
| [id] | <code>string</code> | Custom ID for multiple consecutive tests |

**Example**  
```js
timeTaken(function() {
    for(let i = 0; i < 1e3; i++) { println(i); }
});
// possible output: 'timeTaken#default: 1000.000000000000 ms'
```
**Example**  
```js
timeTaken(function() {
    for(let i = 0; i < 1e3; i++) { println(i); }
}, '1000');
// possible output: 'timeTaken#1000: 1000.000000000000 ms'
timeTaken(function() {
    for(let i = 0; i < 1e2; i++) { println(i); }
}, '100');
// possible output: 'timeTaken#100: 100.000000000000 ms'
```