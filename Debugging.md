- [Browser Console](#browser-console)
    - [CDN](#cdn)
    - [KA](#ka)
- [Breakpoints](#breakpoints)

---

## Browser Console
Google Chrome and Firefox both offer their own suite of developer tools; Chrome
offers
[Chrome DevTools](https://developers.google.com/web/tools/chrome-devtools/?utm_source=devtools),
and Firefox has its [Developer Tools](https://developer.mozilla.org/en-US/docs/Tools).

### CDN
Using the CDN build is recommended as it is how Essentials was made. Functions within the Essentials library are available directly while all functions and variables declared in the Khan Academy Processing Environment (KAPE) are in the `e` object.

1. [Open the browser console](https://github.com/bhavjitChauhan/Essentials/wiki/Troubleshooting#browser-console)
2. Change the browser context to `pjs` or "www.kasandbox.org" (see [Chrome](https://developer.chrome.com/docs/devtools/console/reference/#context) or [Firefox](https://developer.mozilla.org/en-US/docs/Tools/Working_with_iframes) documentation)

### KA
Since local builds are entirely in the KAPE, the `e` object cannot be defined in the iframe's context. All functions and variables, including Essentials, will only be accessible from the `e` object.

1. [Open the browser console](https://github.com/bhavjitChauhan/Essentials/wiki/Troubleshooting#browser-console)
2. Change the browser context to `pjs` or "www.kasandbox.org" (see [Chrome](https://developer.chrome.com/docs/devtools/console/reference/#context) or [Firefox](https://developer.mozilla.org/en-US/docs/Tools/Working_with_iframes) documentation)
3. Defined the `e` object:
```js
const e = Processing.instances[0];
```

## Breakpoints
By disabling JSHint in the KAPE the [console object](https://github.com/bhavjitChauhan/Essentials/wiki/JSHint#console-object) along with [other useful features](https://github.com/bhavjitChauhan/Essentials/wiki/JSHint) is available.

Use the `console.trace()` method to get a stack trace.
```js
console.trace();
```

The KAPE should be the first enteries named something like `V####:###` where the "#" symbol is a random integer. The hyperlink will jump to a tile containing the raw JavaScript code after Khan Academy injects it's loop protectors, security features, etc.

In Chrome DevTools, the debuger panel is located to the right of the source code and contains several features see [Debug JavaScript](https://developer.chrome.com/docs/devtools/javascript/).

:information_source: | The temporary file (`V####:###`) is changed every time a change is made to the code in Khan Academy.
:---: | :---