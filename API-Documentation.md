# Weer API Documentation

## Weer.Utils

File: `weer-repo/src/src/utils.js`
Objectives:
1. Help in catching errors with weer.
2. Help to write more robust code.

### Utils.mandatory

```js
const foo = function foo(one = 'one', two = Utils.mandatory()) {
  /*...*/
};
foo('one'); // Throws error.
foo('one', 'two'); // No error.
foo('one', null); // No error.
foo('one', undefined); // Throws error (surprise).
```

### Utils.throwIfError

Throws first argument if it is `== true`.

```js
const foo = function foo(cb) {
  /*...*/
  const error = new Error('oops');
  cb(error, result);
};
foo(Utils.throwIfError); // Throws Error('oops').
```

### Utils.checkChromeError

Checks `chrome.runtime.lastError` and returns `new Error(message)` or nothing.
```js
chrome.runtime.openOptionsPage(
  () => {
    const err = Utils.checkChromeError(); // Error if no options page in `manifest.json`.
    /*...*/
  }
);
```

### Utils.timeouted

TBD

### Utils.chromified

TBD

### Utils.getOrDie

TBD

### Utils.assert

TBD