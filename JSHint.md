- [ES6+ Features](#es6-features)
  - [Variable Declarations](#variable-declarations)
  - [Console Object](#console-object)
  - [BigInt Object](#bigont-object)
  - [JSON Object](#json-object)
  - [Limitations](#json-object)
- [Libraries](#libraries)
  - [jQuery](#jquery)
  - [Underscore](#underscore)
  - [Backbone](#backbone)

---

By default, Khan Academy uses JSHint to disallow some functionality in the Khan
Academy Processing Environment (KAPE). By using the `ignore` [JSHint directive](https://jshint.com/docs/)
some features from newer ECMAScript revisions become available.
```js
// jshint ignore: start
```

## ES6+ Features

### Variable Declarations
[`let`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/let)
and
[`const`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/const)
documentation

[ECMAScript 6](https://262.ecma-international.org/6.0/) introduced the `let` and `const` keywords to JavaScript.

The KAPE treats `var`, `let` and `const` the same. They are merely aesthetic.

#### Example
```js
let x = 0;
const foo = 'bar';
```

### Console Object
[Documentation](https://developer.mozilla.org/en-US/docs/Web/API/console)

A more powerful alternative to the `println` function. The `console` object provides access to the browser's debugging console.

#### Example
Given an object `obj`:
```js
let obj = {
    a: 1,
    b: 2
}
```
The traditional method of debugging in the KAPE environment is by calling the
`println` function:
```js
println(obj);
```
![Canvas Console output](https://i.ibb.co/zHKK9JQ/chrome-oqa-GDhp-G7m.png)

The output of `console.log` is more useful, especially with more complex
objects.

```js
console.log(obj);
```
![Chrome DevTools Console
output](https://i.ibb.co/DptxXFj/chrome-t-Gt-An-Rw-O7a.png)

```js
console.table(obj);
```
![Chrome DevTools Console
output](https://i.ibb.co/hHhZnZH/chrome-UCfvw-Ru1-AZ.png)

Google Chrome and Firefox both offer their own suite of developer tools; Chrome
offers
[Chrome DevTools](https://developers.google.com/web/tools/chrome-devtools/?utm_source=devtools),
and Firefox has its [Developer Tools](https://developer.mozilla.org/en-US/docs/Tools).

### BigInt Object
[Documentation](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/BigInt)

A solution for working with large numbers. The `MAX_SAFE_INTEGER` in JavaScript is `2 ^ 53 - 1`, after which the results are inconsistent or wrong.

#### Example
To add two large integers:
```js
let a = BigInt('31415926535897932384626433832795');
let b = BigInt('27182818284590452353602874713526');

console.log(a + b);
// expected output: 58598744820488384738229308546321n
```

### JSON Object
[Documentation](https://developer.mozilla.org/en-US/docs/Learn/JavaScript/Objects/JSON)

A convinient solution when working with transfering data into and out of Khan Academy, specifically the [`JSON.parse()`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/JSON/parse) and [`JSON.stringify()`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/JSON/stringify) methods.

### Limitations
Khan Academy still has restrictions on new features. The following is an incomplete list of some of these features:

 - [Arrow function expressions](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Functions/Arrow_functions)
 - [Classes](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Classes)
 - [Destructuring assignment](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/Destructuring_assignment)
 - [Template literals](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Template_literals) (see [`format`](https://bhavjitchauhan.github.io/Essentials/module-Text.html#~format) and [`printf()`](https://bhavjitchauhan.github.io/Essentials/global.html#printf))

## Libraries
The following libraries are dependencies for the Khan Academy website, there
are no additional wait times or boilerplate code to use them.

The only caveat being that Khan Academy doesn't use the latest version of these
libraries. Some "newer" features may be missing.

[Live Example](https://www.khanacademy.org/cs/-/5087622709329920)

### jQuery 2.1.1
[Website](https://jquery.com/) |
[Documentation](https://api.jquery.com/) |
[Source](https://github.com/jquery/jquery)

jQuery is a fast, small, and feature-rich JavaScript library. It makes things like HTML document traversal and manipulation, event handling, animation, and Ajax much simpler with an easy-to-use API that works across a multitude of browsers

### Underscore 1.4.4
[Documentation](https://cdn.rawgit.com/jashkenas/underscore/1.4.4/index.html) |
[Source](https://github.com/jashkenas/underscore/tree/484bdb43ec4a9dd6a40e60a2d25317bec7aeb43f)

Underscore is a JavaScript library that provides a whole mess of useful
functional programming helpers without extending any built-in objects.

### Backbone 1.0.0
[Documentation](https://cdn.rawgit.com/jashkenas/backbone/1.0.0/index.html) |
[Source](https://github.com/jashkenas/backbone/tree/699fe3271262043bb137bae97bd0003d6d193f27)

Backbone.js gives structure to web applications by providing models with
key-value binding and custom events, collections with a rich API of enumerable
functions views with declarative event handling and connects it all to your
existing API over a RESTful JSON interface.
