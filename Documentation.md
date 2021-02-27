## Modules

<dl>
<dt><a href="#module_Color">Color</a></dt>
<dd></dd>
<dt><a href="#module_Text">Text</a></dt>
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
<dt><a href="#CANVAS">CANVAS</a></dt>
<dd><p>Canvas jQuery selector.</p>
</dd>
<dt><a href="#CANVAS_LOG">CANVAS_LOG</a></dt>
<dd><p>Canvas log jQuery selector.</p>
</dd>
</dl>


## Functions

<dl>
<dt><a href="#clearLogs">clearLogs()</a></dt>
<dd><p>Alias for <code>_clearLogs()</code>.</p>
</dd>
<dt><a href="#noop">noop()</a></dt>
<dd><p>Literally does nothing.</p>
</dd>
<dt><a href="#restart">restart()</a></dt>
<dd><p>Alias for <code>Program.restart()</code></p>
</dd>
<dt><a href="#chainAsync">chainAsync(fns)</a></dt>
<dd><p>Calls multiple functions asynchronously.</p>
</dd>
<dt><a href="#attempt">attempt(fn, ...args)</a></dt>
<dd><p>Attempts to invoke a function with the provided arguments, returning either
     the result or an error.</p>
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
<dt><a href="#generateUUID">generateUUID()</a> ⇒ <code>string</code></dt>
<dd><p>Generates a <a href="https://en.wikipedia.org/wiki/Universally_unique_identifier">UUID</a>.</p>
</dd>
<dt><a href="#getColonTime">getColonTime()</a> ⇒ <code>string</code></dt>
<dd><p>Returns a string of the form <code>HH:MM:SS</code>.</p>
</dd>
<dt><a href="#inherit">inherit(subClass, superClass)</a></dt>
<dd><p>Efficiently inherits properties from the parent class to the child class.</p>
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
<dt><a href="#pop">pop()</a></dt>
<dd><p>Equivalent to using
<a href="http://processingjs.org/reference/popMatrix_/">popMatrix</a> and
<a href="http://processingjs.org/reference/popStyle_/">popStyle</a>.</p>
</dd>
<dt><a href="#mostPerformant">mostPerformant(fns, [iterations])</a> ⇒ <code>Object</code></dt>
<dd><p>The functions will be called <em>x</em> number of times. Their times will be how long
they took to run <em>x</em> number of times. The more iterations, the more accurate
the result.</p>
<p>Running resource-intensive function may result in an infinite loop error. You
can bypass this using the <a href="#clean">clean</a> function.</p>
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
  * [~hexToRGB(hex)](#module_Color..hexToRGB) ⇒ <code>color</code>
  * [~HSBToRGB(x, [s], [v])](#module_Color..HSBToRGB) ⇒ <code>string</code>
  * [~RGBToHex(x, [g], [b])](#module_Color..RGBToHex) ⇒ <code>string</code>
  * [~RGBToHSB(x, [g], [b])](#module_Color..RGBToHSB) ⇒ <code>string</code>
  * [~toHSB(x, [g], [b])](#module_Color..toHSB) ⇒ <code>color</code> \| <code>array</code>
  * [~toRGB(x, [s], [v])](#module_Color..toRGB) ⇒ <code>color</code> \| <code>array</code>

<a name="module_Color..RED"></a>

### Color~RED

Essentials includes the [CSS color names](w3schools.com/colors/colors_names.asp) in the format `COLORNAME`.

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

Essentials includes the [CSS color names](w3schools.com/colors/colors_names.asp) in the format `COLORNAME`.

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

Essentials includes the [CSS color names](w3schools.com/colors/colors_names.asp) in the format `COLORNAME`.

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

<a name="module_Color..hexToRGB"></a>

### Color~hexToRGB(hex) ⇒ <code>color</code>

Converts hex to RGB color type.

**Kind**: inner method of [<code>Color</code>](#module_Color)  
**Returns**: <code>color</code> - RGB color value  

| Param | Type                | Description                                     |
| ----- | ------------------- | ----------------------------------------------- |
| hex   | <code>string</code> | Hex color value, optional `#`; can be shorthand |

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

| Param | Type                                      | Description        |
| ----- | ----------------------------------------- | ------------------ |
| x     | <code>number</code> \| <code>color</code> | Hue value or color |
| [s]   | <code>number</code>                       | Saturation value   |
| [v]   | <code>number</code>                       | Brightness value   |

**Example**  

```js
let c = HSBToRGB(85, 255, 255);
println(c);
// expected output: -16711936
background(c);
// expected outcome: green background
```

<a name="module_Color..RGBToHex"></a>

### Color~RGBToHex(x, [g], [b]) ⇒ <code>string</code>

Converts RGB to hex color type.

**Kind**: inner method of [<code>Color</code>](#module_Color)  
**Returns**: <code>string</code> - Hex color value  

| Param | Type                                      | Description        |
| ----- | ----------------------------------------- | ------------------ |
| x     | <code>number</code> \| <code>color</code> | Red value or color |
| [g]   | <code>number</code>                       | Green value        |
| [b]   | <code>number</code>                       | Blue value         |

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

| Param | Type                                      | Description        |
| ----- | ----------------------------------------- | ------------------ |
| x     | <code>number</code> \| <code>color</code> | Red value or color |
| [g]   | <code>number</code>                       | Green value        |
| [b]   | <code>number</code>                       | Blue value         |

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

| Param | Type                                      | Description                 |
| ----- | ----------------------------------------- | --------------------------- |
| x     | <code>string</code> \| <code>color</code> | Hex, red or HSB color value |
| [g]   | <code>number</code>                       | Green value                 |
| [b]   | <code>number</code>                       | Blue value                  |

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

| Param | Type                                      | Description                 |
| ----- | ----------------------------------------- | --------------------------- |
| x     | <code>string</code> \| <code>color</code> | Hex, hue or RGB color value |
| [s]   | <code>number</code>                       | Saturation value            |
| [v]   | <code>number</code>                       | Brightness value            |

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
  * [~font(name, [size], ...properties)](#module_Text..font) ⇒ <code>font</code>
  * [~formatDuration(ms)](#module_Text..formatDuration) ⇒ <code>string</code>
  * [~highlightText(string, [x], [y], [highlightColor])](#module_Text..highlightText)
  * [~lightOrDarkText(backgroundColor)](#module_Text..lightOrDarkText) ⇒ <code>number</code>
  * [~multicoloredText(string, x, y)](#module_Text..multicoloredText)
  * [~ordinalSuffix(n)](#module_Text..ordinalSuffix) ⇒ <code>string</code>
  * [~outlineText(string, x, y, [outlineColor])](#module_Text..outlineText)
  * [~pluralize(value, word, [plural])](#module_Text..pluralize)
  * [~wordWrap(str, max, [br])](#module_Text..wordWrap)
  * [~underlineText(string, x, y, [underlineColor], [underlineWeight])](#module_Text..underlineText)

<a name="module_Text..font"></a>

### Text~font(name, [size], ...properties) ⇒ <code>font</code>

Sets font, size and other [CSS font properties](https://developer.mozilla.org/en-US/docs/Web/CSS/font).

**Kind**: inner method of [<code>Text</code>](#module_Text)  
**Returns**: <code>font</code> - Created font  

| Param         | Type                                     | Description          |
| ------------- | ---------------------------------------- | -------------------- |
| name          | <code>string</code> \| <code>font</code> | Name of font or font |
| [size]        | <code>number</code>                      | Font size            |
| ...properties | <code>string</code>                      | CSS font properties  |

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

<a name="module_Text..formatDuration"></a>

### Text~formatDuration(ms) ⇒ <code>string</code>

Converts milliseconds to a readable format of duration.

**Kind**: inner method of [<code>Text</code>](#module_Text)  
**Returns**: <code>string</code> - Readable format of duration.  
**Link**: https://www.30secondsofcode.org/js/s/format-duration  

| Param | Type                | Description              |
| ----- | ------------------- | ------------------------ |
| ms    | <code>number</code> | Duration in milliseconds |

**Example**  

```js
let martianDay = 88775244;
console.log(formatDuration(martianDay));
// expected output: '1 day, 39 minutes, 35 seconds, 244 milliseconds'
```

<a name="module_Text..highlightText"></a>

### Text~highlightText(string, [x], [y], [highlightColor])

Draws a string with a highlight background.

**Kind**: inner method of [<code>Text</code>](#module_Text)  

| Param            | Type                | Default                              | Description                   |
| ---------------- | ------------------- | ------------------------------------ | ----------------------------- |
| string           | <code>string</code> |                                      | String to be highlighted      |
| [x]              | <code>number</code> | <code>0</code>                       | x-coordinate value            |
| [y]              | <code>number</code> | <code>&#x27;text height&#x27;</code> | y-coordinate value            |
| [highlightColor] | <code>number</code> | <code>YELLOW</code>                  | Color of highlight background |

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

<a name="module_Text..lightOrDarkText"></a>

### Text~lightOrDarkText(backgroundColor) ⇒ <code>number</code>

Determines if text should be black or white based on background color.

**Kind**: inner method of [<code>Text</code>](#module_Text)  
**Returns**: <code>number</code> - Color of text  

| Param           | Type                | Description         |
| --------------- | ------------------- | ------------------- |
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
    let TEST_COLOR = color(h, s, b);
    background(TEST_COLOR);
    fill(lightOrDarkText(hex(h, 2) + hex(s, 2) + hex(b, 2)));
    text("TEXT", width / 2, height / 2);
};
```

<a name="module_Text..multicoloredText"></a>

### Text~multicoloredText(string, x, y)

Draws text with multiple colors that are passed in using special syntax.

**Kind**: inner method of [<code>Text</code>](#module_Text)  

| Param  | Type                | Description        |
| ------ | ------------------- | ------------------ |
| string | <code>string</code> | Input string       |
| x      | <code>number</code> | x-coordinate value |
| y      | <code>number</code> | y-coordinate value |

**Example**  

```js
let str = 'Multi-[255,0,0]Colored\n[0,255,0]Text';
fill(BLUE);
multicoloredText(str, 25, 25);
```

<a name="module_Text..ordinalSuffix"></a>

### Text~ordinalSuffix(n) ⇒ <code>string</code>

Takes a number and returns it as a string with the correct ordinal indicator
suffix.

**Kind**: inner method of [<code>Text</code>](#module_Text)  
**Returns**: <code>string</code> - Number with ordinal suffix.  
**Link**: https://www.30secondsofcode.org/js/s/to-ordinal-suffix  

| Param | Type                                       | Description |
| ----- | ------------------------------------------ | ----------- |
| n     | <code>number</code> \| <code>string</code> | Number      |

**Example**  

```js
println(ordinalSuffix(123));
// expected output: '123rd'
```

<a name="module_Text..outlineText"></a>

### Text~outlineText(string, x, y, [outlineColor])

Draws text with an outline.

**Kind**: inner method of [<code>Text</code>](#module_Text)  

| Param          | Type                | Default            | Description           |
| -------------- | ------------------- | ------------------ | --------------------- |
| string         | <code>string</code> |                    | String to be outlined |
| x              | <code>number</code> |                    | x-coordinate value    |
| y              | <code>number</code> |                    | y-coordinate value    |
| [outlineColor] | <code>number</code> | <code>BLACK</code> | Color of outline      |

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
**See**: printf  

| Param    | Type                | Default                                     | Description            |
| -------- | ------------------- | ------------------------------------------- | ---------------------- |
| value    | <code>number</code> |                                             | Number of items        |
| word     | <code>string</code> |                                             | Word to pluralize      |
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

<a name="module_Text..wordWrap"></a>

### Text~wordWrap(str, max, [br])

Wraps a string to a given number of characters using a string break
character.

**Kind**: inner method of [<code>Text</code>](#module_Text)  
**Link**: https://www.30secondsofcode.org/js/s/word-wrap  

| Param | Type                | Default                                  | Description                           |
| ----- | ------------------- | ---------------------------------------- | ------------------------------------- |
| str   | <code>string</code> |                                          | String to be wrapped                  |
| max   | <code>number</code> |                                          | Maximum number of characters per line |
| [br]  | <code>string</code> | <code>&quot;&#x27;\\n&#x27;&quot;</code> | Custom break character                |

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

<a name="module_Text..underlineText"></a>

### Text~underlineText(string, x, y, [underlineColor], [underlineWeight])

Draws text underlined.

**Kind**: inner method of [<code>Text</code>](#module_Text)  

| Param             | Type                | Default            | Description           |
| ----------------- | ------------------- | ------------------ | --------------------- |
| string            | <code>string</code> |                    | Text to be underlined |
| x                 | <code>number</code> |                    | x-coordinate value    |
| y                 | <code>number</code> |                    | y-coordinate value    |
| [underlineColor]  | <code>color</code>  | <code>BLACK</code> | Color of underline    |
| [underlineWeight] | <code>number</code> |                    | Weight of underline   |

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
<a name="CANVAS"></a>

## CANVAS

Canvas jQuery selector.

**Kind**: global variable  
**Example**  

```js
// Log canvas element style to browser console
console.log($(CANVAS).attr('style)');
```

<a name="CANVAS_LOG"></a>

## CANVAS\_LOG

Canvas log jQuery selector.

**Kind**: global variable  
**Example**  

```js
// Log canvas log text to browser console
console.log($(CANVAS_LOG).text());
```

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

Literally does nothing.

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
<a name="chainAsync"></a>

## chainAsync(fns)

Calls multiple functions asynchronously.

**Kind**: global function  
**Link**: https://www.30secondsofcode.org/js/s/chain-async  

| Param | Type               | Description                        |
| ----- | ------------------ | ---------------------------------- |
| fns   | <code>Array</code> | Array containing functions to call |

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

<a name="attempt"></a>

## attempt(fn, ...args)

Attempts to invoke a function with the provided arguments, returning either
     the result or an error.

**Kind**: global function  
**Link**: https://www.30secondsofcode.org/js/s/attempt  

| Param   | Type            | Description          |
| ------- | --------------- | -------------------- |
| fn      |                 | Function to attempt. |
| ...args | <code>\*</code> | Functions arguments. |

<a name="clean"></a>

## clean(fn) ⇒ <code>function</code>

Khan Academy adds a few lines of code to every function created to prevent
the webpage from freezing. This can be a hinderance when running more
resource-intensive code.

**Kind**: global function  
**Summary**: Removes Khan Academy's loop protection code from functions.  
**Returns**: <code>function</code> - Cleaned function.  
**Link**: https://khanacademy.org/cs/-/5594326276014080  

| Param | Type                  | Description            |
| ----- | --------------------- | ---------------------- |
| fn    | <code>function</code> | Function to be cleaned |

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

| Param | Type                  | Description    |
| ----- | --------------------- | -------------- |
| fn    | <code>function</code> | Given function |

**Example**  

```js
const isEven = function(num) {
    return num % 2 === 0;
}
const isOdd = complement(isEven);
```

<a name="generateUUID"></a>

## generateUUID() ⇒ <code>string</code>

Generates a [UUID](https://en.wikipedia.org/wiki/Universally_unique_identifier).

**Kind**: global function  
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

| Param      | Type                  | Description              |
| ---------- | --------------------- | ------------------------ |
| subClass   | <code>function</code> | Class to be inherited to |
| superClass | <code>function</code> | Class to inherit from    |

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

<a name="isFont"></a>

## isFont(obj)

Checks if object is a Khan Academy font object.

**Kind**: global function  
**See**: font  

| Param | Type                |
| ----- | ------------------- |
| obj   | <code>Object</code> |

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

| Param | Type                |
| ----- | ------------------- |
| obj   | <code>Object</code> |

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

| Param | Type                |
| ----- | ------------------- |
| obj   | <code>Object</code> |

**Example**  

```js
let s = getSound("retro/boom1");
println(isSound(s));
// expected output: true
```

<a name="pop"></a>

## pop()

Equivalent to using
[popMatrix](http://processingjs.org/reference/popMatrix_/) and
[popStyle](http://processingjs.org/reference/popStyle_/).

**Kind**: global function  
**See**: push  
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

<a name="mostPerformant"></a>

## mostPerformant(fns, [iterations]) ⇒ <code>Object</code>

The functions will be called _x_ number of times. Their times will be how long
they took to run _x_ number of times. The more iterations, the more accurate
the result.

Running resource-intensive function may result in an infinite loop error. You
can bypass this using the [clean](#clean) function.

**Kind**: global function  
**Summary**: Calculates fastest function in terms of iterations.  
**Returns**: <code>Object</code> - Index of function which performed fastest and times
 recorded  
**Link**: https://www.30secondsofcode.org/js/s/most-performant  

| Param        | Type                | Default          | Description                                |
| ------------ | ------------------- | ---------------- | ------------------------------------------ |
| fns          | <code>Array</code>  |                  | Functions to be compared                   |
| [iterations] | <code>number</code> | <code>1e4</code> | Number of times function should be invoked |

**Example**  

```js
let testees = {
    'debug': debug,
    'console.log': console.log
};
let test = mostPerformant(Object.values(testees));
console.log(Object.keys(testees)[test.winner] + ' performed faster.');
// possible output: 'console.log performed faster.'
```

<a name="printf"></a>

## printf(assertion, arguments)

Prints formatted string to canvas console.

**Kind**: global function  

| Param     | Type                | Description        |
| --------- | ------------------- | ------------------ |
| assertion | <code>string</code> | String with format |
| arguments | <code>\*</code>     | Arguments          |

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
**See**: pop  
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

| Param | Type                | Default        | Description   |
| ----- | ------------------- | -------------- | ------------- |
| [min] | <code>number</code> | <code>0</code> | Minimum value |
| max   | <code>number</code> |                | Maximum value |

**Example**  

```js
printf('Random integer between 1 and 5 (inclusive): %', randomInt(1, 5));
```

**Example**  

```js
printf('Random integer between 0 and 5 (inclusive): %', randomInt(5));
```

<a name="timeTaken"></a>

## timeTaken(callback, [id])

Measures the time it takes for a function to execute and logs to browser
console.

**Kind**: global function  
**Link**: https://www.30secondsofcode.org/js/s/time-taken  

| Param    | Type                  | Description                              |
| -------- | --------------------- | ---------------------------------------- |
| callback | <code>function</code> | Function to be measured                  |
| [id]     | <code>string</code>   | Custom ID for multiple consecutive tests |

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