Depack works best with _ES6_ modules. All new code should be written with `import/export` statements because it's the standard that takes the implementations away from hacking assignments to `module.exports` which people used to use in a variety of possibly imaginable ways, e.g.,

<details>
<summary>Show <code>lazyProperty</code> use from <code>depd</code></summary>

```js
lazyProperty(module.exports, 'eventListenerCount', function eventListenerCount () {
  return EventEmitter.listenerCount || require('./event-listener-count')
})

/**
 * Define a lazy property.
 */

function lazyProperty (obj, prop, getter) {
  function get () {
    var val = getter()

    Object.defineProperty(obj, prop, {
      configurable: true,
      enumerable: true,
      value: val
    })

    return val
  }

  Object.defineProperty(obj, prop, {
    configurable: true,
    enumerable: true,
    get: get
  })
}
```
</summary>
</details>

<details>
<summary>Show <code>module.exports</code> use from <code>debug</code></summary>

```js
module.exports = require('./common')(exports);

const {formatters} = module.exports;
```
</summary>
</details>

Unlike the examples above, the infrastructure built with _Depack_ always uses modules when writing JavaScript, because that's the main static analysis method supported by _Depack_. The require statements are also supported, but when a require is broken up by a comment like `require(/*depack*/'dep')`, it is kept and the module will be dynamically loaded at runtime.

_ES6 modules_ make the correct static analysis of programs possible since exports now are not some random object that can change at runtime by code, but a set of concrete APIs, that is, the single `default` and all `named` exports. When every single dependency of the compiled file is a module, there are no issues or special things to think about. However, when a package tries to use a CommonJS module, there are the following compatibility rules dictated by the current version of _GCC_.

<p align="center"><a href="#table-of-contents">
  [[/.documentary/section-breaks/0.svg]]
</a></p>

## Enabling Processing Of CommonJS Modules

The _Closure Compiler_ requires a special flag `--process_common_js_modules` to enable processing _CommonJS_ modules, otherwise, files will be treated as ES6 modules and when trying to make an import, there would be an error saying that the properties being imported are not found in the module:

<table>
<tr><th colspan="2"></th></tr>
<tr><td>

```js
// ecma.js
import commonJs from './common-js'

console.log('Requiring a CommonJS'
  + ' from ecma:')
console.log(commonJs)



// The default import
// using the import keyword 🙏🏾
// 2018+ JavaScript <3
```
</td><td>

```js
// common-js
const commonJs2 = require('./common-js2')

module.exports = () => {
  console.log('Def CJS')
}
module.exports['named'] = () => {
  console.log('Named CJS')
}

console.log('Requiring CJS '
  + 'from CJS:')
console.log(commonJs2)
```
</td></tr>
<tr><td  colspan="2"></td></tr>
<tr><td colspan="2">

```js
Exit code 1
e/2/ecma.js:2: ERROR - [JSC_DOES_NOT_HAVE_EXPORT] Requested module does not have an export "default".
import commonJs from './common-js'
^

1 error(s), 0 warning(s)

```
</td></tr>
<tr><td colspan="2"></td></tr>
</table>

_Depack_ will perform static analysis by looking at all dependencies recursively. When it sees an import (or a require statement) that references an external package, it will find its `package.json` to find out the `main` and `module` fields. If the `main` field is found, the package is marked as _CommonJS_ module, and the `--process_common_js_modules` flag will be added, otherwise, the file is just added with `--js` flag.

The require statement will not trigger the addition of the flag if:

- [x] It appears in the entry file passed to _Depack_. It makes it possible to do common things like the example below:
    ```js
    const version = require('../package.json')['version']
    console.log(version)
    // 1. the compiled file must have the same relative path as source
    // 2. use only for bins, as if used in a lib, the container package's
    //    package.json will be read.
    ```
- [x] It's not pure, e.g., a comment is added `require(/**/'depack')`

In scenarios above, the compiler will leave the `require` call as it is because there was no `process_common_js_modules` flag. However, if there were other packages in _CommonJS_ format (required via the `main` field of their `package.json`), **ALL** requires will be processed. If _Depack_ didn't detect a _CommonJS_ module when you know there is one, just add the flag manually. Finally, _Depack_ assumes that the entry point is in ES6.

<p align="center"><a href="#table-of-contents">
  [[/.documentary/section-breaks/1.svg]]
</a></p>

## Single Default Export

It is not possible to import named exports from _CommonJS_ modules. There is a single default export that must be imported, and named exports will be its properties.

> tldr;
>    ```js
>    import commonJs from 'common-js'
>    commonJs('hello')
>    commonJs.named('world')
>    ```

<table>
<tr><th colspan="2">A <em>CommonJS</em> package required from an ECMA module will have only a single default exported object, with named exports defined on it.
</th></tr>
<tr><td colspan="2">

```js
import commonJs from 'common-js'
commonJs('hello')
commonJs.named('world')
```
</td></tr>
<tr><td colspan="2">There are no named exports to be used in destructuring of the <code>import</code> statement.</td></tr>
<tr><td colspan="2">

```js
// ecma.js
import commonJs from './common-js'

console.log('Requiring a CommonJS'
  + ' from ecma:')
console.log(commonJs)



// The default import
// using the import keyword 🙏🏾
// 2018+ JavaScript <3
```
</td></tr>
<tr><td colspan="2"><em>ECMA modules'</em> compatibility works by calling the default export from code, and named exports from within the imported object's namespace, i.e., without named imports but by referencing the imported object.</td></tr>
<tr><td>

```js
// common-js
const commonJs2 = require('./common-js2')

module.exports = () => {
  console.log('Def CJS')
}
module.exports['named'] = () => {
  console.log('Named CJS')
}

console.log('Requiring CJS '
  + 'from CJS:')
console.log(commonJs2)
```
</td><td>

```js
// common-js2.js
module.exports = () => {
  console.log('Def CJS2')
}
exports.named = () => {
  console.log('Named CJS2')
}





// standard Node require
```
</td></tr>
<tr><td colspan="2">The <em>CommonJS</em> can be required by other <em>CommonJS</em> modules in the standard <code>require</code> way. Although the non-quoted properties on <code>exports</code> will be renamed, this is an internal optimisation meaning that in code, all references to the properties will also be renamed.</td></tr>
</table>


<table>
<tr><th colspan="2">
To use CJS from Ecma, import a single default export, and access its properties for named exports.
</th></tr>
<tr><td>

<details>
<summary>Show Compiled Version</summary>

```js
'use strict';
var a = {};
a = () => {
  console.log("Def CJS2");
};
a.a = () => {
  console.log("Named CJS2");
};
var b = () => {
  console.log("Def CJS");
};
b.named = () => {
  console.log("Named CJS");
};
console.log("Requiring CJS from CJS:");
console.log(a);
console.log("Requiring a CommonJS from ecma:");
console.log(b);
```
</details>
</td>
<td>

```js
Requiring CJS from CJS:
{ [Function: a] a: [Function] }
Requiring a CommonJS from ecma:
{ [Function: b] named: [Function] }
```
</td></tr>
</table>


