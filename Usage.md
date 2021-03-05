- [Standard Integration](#standard-integration)
- [Draw Loop](#draw-loop)
- [Alternative Integration](#alternative-integration)
- [Local Builds](#local-builds)

---

Apart from the basic example of a static program given in the [README](https://github.com/bhavjitChauhan/Essentials/blob/master/README.md), using Essentials isn't much different from writing a regular Khan Academy program.

## Standard Integration

To get Essentials up and running, the steps from the README are sufficient.

```js
$.ajaxSetup({ cache: true });
$.getScript('https://cdn.jsdelivr.net/gh/bhavjitChauhan/essentials@1/essentials.min.js',
    function() {
        // your code here
    }
);
```

Alternatively, code can be stored in a `main` function which is called when the library is loaded.

```js
function main() {
    // your code here
}
$.ajaxSetup({ cache: true });
$.getScript('https://cdn.jsdelivr.net/gh/bhavjitChauhan/essentials@1/essentials.min.js', main);
```

## Draw Loop

To use Essentials with a program that utilizes the draw loop, a `main` function is suggested.

```js
function main() {
   // your code here
}
```

In the `getScript` method, set the `draw` variable to the `main` function.

```js
$.ajaxSetup({ cache: true });
$.getScript('https://cdn.jsdelivr.net/gh/bhavjitChauhan/essentials@1/essentials.min.js',
    function() {
        draw = main;
    }
);
```

[Live Example](https://www.khanacademy.org/cs/-/6197911349575680)

## Alternative Integration

For an easier and simpler approach to integrating the Essentials library with pre-existing code, the following approach can be used.

```js
$.ajaxSetup({ cache: true });
$.getScript('https://cdn.jsdelivr.net/gh/bhavjitChauhan/essentials@1/essentials.min.js',
    function() {
        if (!_core_initialized_) Program.restart();
    }
);

// your code here
```

[Live Example](https://www.khanacademy.org/cs/-/4787689963864064)

:warning: | This approach is not recommended as it might fall into a continuous feedback loop if Khan Academy disables this functionality, the jsDelivr service goes down, or a problem with Essentials arises.
:---: | :---

## Khan Academy Builds

To use the local builds simply copy the code directly from the [build](https://github.com/bhavjitChauhan/Essentials/tree/master/build) directory suffixed with `ka` or use the custom [Essentials Builder](https://bhavjitchauhan.github.io/Essentials/builder.html) to generate the components you need.

[Live Example](https://www.khanacademy.org/cs/-/5610936794038272)