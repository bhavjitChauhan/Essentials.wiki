- [ES6+ Features](#es6-features)
  - [Variable Declarations](#variable-declarations)
    - [Example](#example)
  - [`console` Object](#console-object)
    - [Example](#example-1)
- [Libraries](#libraries)
  - [jQuery](#jquery)
  - [Underscore](#underscore)
  - [Backbone](#backbone)

---

By default, Khan Academy uses JSHint to disallow some functionality in the Khan
Academy Processing Environment (KAPE). By using the `ignore` [JSHint directive](https://jshint.com/docs/)
some features from newer ECMAScript revisions become available.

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

### `console` Object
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
functions, views with declarative event handling, and connects it all to your
existing API over a RESTful JSON interface.
