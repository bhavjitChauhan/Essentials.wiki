## Modules

<dl>
<dt><a href="#module_centeredObjectText">centeredObjectText</a></dt>
<dd></dd>
<dt><a href="#module_highlightText">highlightText</a></dt>
<dd></dd>
<dt><a href="#module_lightOrDarkText">lightOrDarkText</a></dt>
<dd></dd>
<dt><a href="#module_multicoloredText">multicoloredText</a></dt>
<dd></dd>
<dt><a href="#module_outlineText">outlineText</a></dt>
<dd></dd>
</dl>

## Constants

<dl>
<dt><a href="#colors">colors</a> : <code>object</code></dt>
<dd><p>Object containing common color values.</p>
</dd>
<dt><a href="#fonts">fonts</a> : <code>object</code></dt>
<dd><p>Object containing basic fonts.</p>
</dd>
</dl>

## Functions

<dl>
<dt><a href="#assert">assert(assertion, [message])</a></dt>
<dd><p>Writes an error message to the console if the assertion is false. If the assertion is true, nothing happens.</p>
</dd>
<dt><a href="#attempt">attempt(fn)</a> ⇒ <code>any</code></dt>
<dd><p>A more convinient alternative to a <code>try</code>/<code>catch</code> block. Silently logs error to browser console, should an exception be thrown.</p>
</dd>
<dt><a href="#chainAsync">chainAsync(fns)</a></dt>
<dd><p>Calls multiple functions asynchronously.</p>
</dd>
<dt><a href="#clean">clean(fn)</a> ⇒ <code>function</code></dt>
<dd><p>Khan Academy adds a few lines of code to every function created to prevent the webpage from freezing. This can be a hinderance when running more resource-intensive code.</p>
</dd>
<dt><a href="#copyToClipboard">copyToClipboard(data)</a></dt>
<dd><p>Copies text to clipboard.</p>
</dd>
<dt><a href="#formatDuration">formatDuration(ms)</a> ⇒ <code>string</code></dt>
<dd><p>Converts milliseconds to a readable format of duration.</p>
</dd>
<dt><a href="#hertz">hertz(fn, [iterations])</a> ⇒ <code>number</code></dt>
<dd><p>Calculates number of times function can run per second.</p>
</dd>
<dt><a href="#inherit">inherit(subClass, superClass)</a></dt>
<dd><p>Efficiently inherts properties from parent class to child class.</p>
</dd>
<dt><a href="#mostPerformant">mostPerformant(fns, [iterations])</a> ⇒ <code>Object</code></dt>
<dd><p>The functions will be called x amount of times. Their times will be how long they took to run x amount of times. The more iterations, the more accurate the result.</p>
<p>Running resource-intensive function may result in a infinite loop error. You can bypass this using the <a href="#clean">clean</a> function.</p>
</dd>
<dt><a href="#noop">noop()</a></dt>
<dd><p>Literally does nothing.</p>
</dd>
<dt><a href="#pop">pop()</a></dt>
<dd><p>Equivalent to using <a href="http://processingjs.org/reference/popMatrix_/">popMatrix</a> and <a href="http://processingjs.org/reference/popStyle_/">popStyle</a>.</p>
</dd>
<dt><a href="#printHTML">printHTML(data)</a></dt>
<dd><p>Prints HTML to canvas console.</p>
</dd>
<dt><a href="#push">push()</a></dt>
<dd><p>Equivalent to using <a href="http://processingjs.org/reference/pushMatrix_/">pushMatrix</a> and <a href="http://processingjs.org/reference/pushStyle_/">pushStyle</a>.</p>
</dd>
</dl>

<a name="module_centeredObjectText"></a>

## centeredObjectText
<a name="module_centeredObjectText..centeredObjectText"></a>

### centeredObjectText~centeredObjectText(object, [margin]) ⇒ <code>string</code>
Returns string containing object values centered in a readable format

**Kind**: inner method of [<code>centeredObjectText</code>](#module_centeredObjectText)  
**Returns**: <code>string</code> - Formatted object  

| Param | Type | Default | Description |
| --- | --- | --- | --- |
| object | <code>object</code> |  | Object to be formatted |
| [margin] | <code>number</code> | <code>&#x27;length of longest string&#x27;</code> | Minimum number of characters per line |

<a name="module_highlightText"></a>

## highlightText
<a name="module_highlightText..highlightText"></a>

### highlightText~highlightText(string, [x], [y], [highlightColor])
Draws a string with a rectangle in the background, as if it were highlighted

**Kind**: inner method of [<code>highlightText</code>](#module_highlightText)  

| Param | Type | Default | Description |
| --- | --- | --- | --- |
| string | <code>string</code> |  | String to be highlighted |
| [x] | <code>number</code> | <code>0</code> | x coordinate value |
| [y] | <code>number</code> | <code>&#x27;text height&#x27;</code> | y coordinate value |
| [highlightColor] | <code>number</code> | <code>&#x27;yellow&#x27;</code> | Color of highlight background |

<a name="module_lightOrDarkText"></a>

## lightOrDarkText
<a name="module_lightOrDarkText..lightOrDarkText"></a>

### lightOrDarkText~lightOrDarkText(backgroundColor) ⇒ <code>number</code>
Determines if text should be black or white based on background color

**Kind**: inner method of [<code>lightOrDarkText</code>](#module_lightOrDarkText)  
**Returns**: <code>number</code> - Color of text  

| Param | Type | Description |
| --- | --- | --- |
| backgroundColor | <code>number</code> | Color of background |

<a name="module_multicoloredText"></a>

## multicoloredText
<a name="module_multicoloredText..multicoloredText"></a>

### multicoloredText~multicoloredText(string, [x], [y])
Displays a string with multiple colors that are passed in using special syntax

**Kind**: inner method of [<code>multicoloredText</code>](#module_multicoloredText)  

| Param | Type | Default | Description |
| --- | --- | --- | --- |
| string | <code>string</code> |  | Input string |
| [x] | <code>number</code> | <code>0</code> | x coordintate value |
| [y] | <code>number</code> | <code>&#x27;text height&#x27;</code> | y coordinate value |

<a name="module_outlineText"></a>

## outlineText
<a name="module_outlineText..outlineText"></a>

### outlineText~outlineText(string, [x], [y], [outlineColor])
Draws a string with an outline

**Kind**: inner method of [<code>outlineText</code>](#module_outlineText)  

| Param | Type | Default | Description |
| --- | --- | --- | --- |
| string | <code>string</code> |  | String to be outlined |
| [x] | <code>number</code> | <code>0</code> | x coordinate value |
| [y] | <code>number</code> | <code>&#x27;text height&#x27;</code> | y coordinate value |
| [outlineColor] | <code>number</code> | <code>0</code> | Color of outline |

<a name="colors"></a>

## colors : <code>object</code>
Object containing common color values.

**Kind**: global constant  
**Example**  
```js
stroke(WHITE);fill(RED);
```
<a name="fonts"></a>

## fonts : <code>object</code>
Object containing basic fonts.

**Kind**: global constant  
**Example**  
```js
textFont(MONO_FONT);
```
<a name="assert"></a>

## assert(assertion, [message])
Writes an error message to the console if the assertion is false. If the assertion is true, nothing happens.

**Kind**: global function  
**Throws**:

- An error is the assertion is false.


| Param | Type | Default | Description |
| --- | --- | --- | --- |
| assertion | <code>boolean</code> |  | Any boolean expression |
| [message] | <code>string</code> | <code>&quot;&#x27;Assertion failed&#x27;&quot;</code> | If the assertion is false, this message is written to the console |

**Example**  
```js
const assertPrime = function(number) {    for(let i = 2, root = Math.sqrt(number); i <= root; i++) {        assert(number % i !== 0, number + ' is not a prime.');    }}assertPrime(36);// expected error: "36 is not a prime."
```
<a name="attempt"></a>

## attempt(fn) ⇒ <code>any</code>
A more convinient alternative to a `try`/`catch` block. Silently logs error to browser console, should an exception be thrown.

**Kind**: global function  
**Summary**: Attempts to invoke a function with the provided arguments, returning either the result or the caught error.  
**Returns**: <code>any</code> - Return value of function.  

| Param | Type | Description |
| --- | --- | --- |
| fn | <code>function</code> | Function to be invoked |

<a name="chainAsync"></a>

## chainAsync(fns)
Calls multiple functions asynchronously.

**Kind**: global function  
**Link**: https://github.com/30-seconds/30-seconds-of-code#chainasync  

| Param | Type | Description |
| --- | --- | --- |
| fns | <code>array</code> | Array containing functions to call |

**Example**  
```js
let array;chainAsync([    function(next) {        console.log('Generating array...');        array = [];        for (let i = 0; i < 10000; i++) {            array.push(Math.random(0, 100));        }        next();    }, function(next) {        console.log('Sorting array...');        array.sort();        next();    }, function() {        console.log(array);    }]);
```
<a name="clean"></a>

## clean(fn) ⇒ <code>function</code>
Khan Academy adds a few lines of code to every function created to prevent the webpage from freezing. This can be a hinderance when running more resource-intensive code.

**Kind**: global function  
**Summary**: Removes Khan Academy's loop protection code from functions.  
**Returns**: <code>function</code> - Cleaned function.  
**Link**: https://khanacademy.org/cs/i/5594326276014080  

| Param | Type | Description |
| --- | --- | --- |
| fn | <code>function</code> | Function to be cleaned |

**Example**  
```js
const drawEllipses = function() {    for (let i = 0; i < 10000; i++) {        ellipse(Math.random(0, width), Math.random(0, height), 10, 10);    }};// expected error: "A for loop is taking too long to run."
```
**Example**  
```js
const drawEllipses = clean(function() {    for (let i = 0; i < 10000; i++) {        ellipse(Math.random(0, width), Math.random(0, height), 10, 10);    }});
```
<a name="copyToClipboard"></a>

## copyToClipboard(data)
Copies text to clipboard.

**Kind**: global function  
**Todo**

- [ ] Fix issue where canvas is shifted up when function is called.


| Param | Type | Description |
| --- | --- | --- |
| data | <code>string</code> | String to be copied |

**Example**  
```js
mouseReleased = function() {    copyToClipboard('https://github.com/bhavjitChauhan/Essentials');};
```
<a name="formatDuration"></a>

## formatDuration(ms) ⇒ <code>string</code>
Converts milliseconds to a readable format of duration.

**Kind**: global function  
**Returns**: <code>string</code> - Readable format of duration.  
**Link**: https://github.com/30-seconds/30-seconds-of-code#attempt  

| Param | Type | Description |
| --- | --- | --- |
| ms | <code>number</code> | Duration in milliseconds |

**Example**  
```js
let martianDay = 88775244;console.log(formatDuration(martianDay));// expected output: "1 day, 39 minutes, 35 seconds, 244 milliseconds"
```
<a name="hertz"></a>

## hertz(fn, [iterations]) ⇒ <code>number</code>
Calculates number of times function can run per second.

**Kind**: global function  
**Returns**: <code>number</code> - Function performance in hertz - cycles per second.  
**Link**: https://github.com/30-seconds/30-seconds-of-code#hz  
**See**: mostPerformant  

| Param | Type | Default | Description |
| --- | --- | --- | --- |
| fn | <code>function</code> |  | Function to be measured |
| [iterations] | <code>number</code> | <code>1e4</code> | Number of times function should be invoked |

**Example**  
```js
// In this case we want to check if it is feasible to run a function inside // a `draw` loop with minimal impact on the frame rateconst letterB = '### \n#  #\n### \n#  #\n### ';const drawGrid = function(grid) {    grid = grid.split('\n');    for (let i in grid) {        for (let j in grid[i]) {            if (grid[i][j] == '#') rect(j * 10, i * 10, 10, 10);       }    }};console.log(hertz(drawGrid));// expected output ≈ 6000// We can conclude from that it is feasible to run this function in a `draw`// loop because it can easily run 6000+ times per second
```
<a name="inherit"></a>

## inherit(subClass, superClass)
Efficiently inherts properties from parent class to child class.

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| subClass | <code>function</code> | Class to be inherited to |
| superClass | <code>function</code> | Class to inherit from |

**Example**  
```js
const Element = function(x, y, w, h) {    this.x = x;    this.y = y;    this.w = w;    this.h = h;};Element.prototype.draw = function() {    rect(this.x, this.y, this.w, this.h);};const Button = function(x, y, w, h) {    Element.call(this, x, y, w, h);};inherit(Button, Element);let b = new Button(100, 100, 150, 50);b.draw();// expected image: rectangle with (100, 100, 150, 50) arguments
```
<a name="mostPerformant"></a>

## mostPerformant(fns, [iterations]) ⇒ <code>Object</code>
The functions will be called x amount of times. Their times will be how long they took to run x amount of times. The more iterations, the more accurate the result.Running resource-intensive function may result in a infinite loop error. You can bypass this using the [clean](#clean) function.

**Kind**: global function  
**Summary**: Calculates fastest function in terms of iterations.  
**Returns**: <code>Object</code> - Index of function which performed fastest and times recorded.  
**Link**: https://github.com/30-seconds/30-seconds-of-code#mostperformant  
**See**

- hertz
- clean


| Param | Type | Default | Description |
| --- | --- | --- | --- |
| fns | <code>array</code> |  | Funtions to be compared |
| [iterations] | <code>number</code> | <code>1e4</code> | Number of times function should be invoked |

**Example**  
```js
let testees = {    'debug': debug,    'console.log': console.log};let test = mostPerformant(Object.values(testees));console.log(Object.keys(testees)[test.winner] + ' performed faster.');// expected output: "console.log performed faster."
```
<a name="noop"></a>

## noop()
Literally does nothing.

**Kind**: global function  
<a name="pop"></a>

## pop()
Equivalent to using [popMatrix](http://processingjs.org/reference/popMatrix_/) and [popStyle](http://processingjs.org/reference/popStyle_/).

**Kind**: global function  
**See**: push  
**Example**  
```js
push();stroke(255);rotate(90);rect(10, 10, 15, 15);pop();// This rectangle will not display the stroke or rotationrect(10, 10, 15, 15);
```
<a name="printHTML"></a>

## printHTML(data)
Prints HTML to canvas console.

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| data | <code>string</code> | Text to be printed to canvas console |

**Example**  
```js
printHTML('<marquee>Hello World!</marquee>');
```
<a name="push"></a>

## push()
Equivalent to using [pushMatrix](http://processingjs.org/reference/pushMatrix_/) and [pushStyle](http://processingjs.org/reference/pushStyle_/).

**Kind**: global function  
**See**: pop  
**Example**  
```js
push();stroke(255);rotate(90);rect(10, 10, 15, 15);pop();// This rectangle will not display the stroke or rotationrect(10, 10, 15, 15);
```
