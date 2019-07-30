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

## Enabling Processing Of CommonJS Modules

The Closure Compiler requires a special flag `--process_common_js_modules` to enable processing CommonJS modules, otherwise, files will be treated as ES6 modules and when trying to make an import, there would be a warning saying "The package does not export the required module":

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
  console.log('default common js export')
}
module.exports['named'] = () => {
  console.log('named common js export')
}

console.log('requiring a cjs from cjs:')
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

_Depack_ will perform static analysis by looking at all dependencies recursively. When it sees an import (or require statement) that references an external package, it will find its `package.json` to find out the `main` and `module` fields. If the `main` field is found, the package is marked as _CommonJS_ module, and the flag will be added. Having a `require` statement in the source code on its own does not trigger the addition of the flag, so that packages can be imported dynamically with `require` if that is what is required. This can be used, for example, to get the current version of the package:

```js
const version = require('../package.json')['version']
console.log(version)
```

And the compiler will leave the `require` call as it is because there was no `process_common_js_modules` flag. However, if there were packages in CommonJS format (required via the `main` field of their `package.json`), ALL requires will be processed. If _Depack_ didn't detect a CommonJS module when you know there is one, just add the flag manually. _Depack_ also assumes that all source code is in ES6 format.

## Single Default Export

> The idea is actually that you can do the following, <em>
>    ```js
>    import commonJs from 'common-js'
>    commonJs('hello')
>    commonJs.named('world')
>    ```

</em>

<table>
<tr><th colspan="2">A <em>CommonJS</em> package required from an ECMA module will have only a single default exported object. The default export will be accessible via the <code>default</code> property, and other methods via all other properties.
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
  console.log('default common js export')
}
module.exports['named'] = () => {
  console.log('named common js export')
}

console.log('requiring a cjs from cjs:')
console.log(commonJs2)
```
</td><td>

```js
// common-js2.js
module.exports = () => {
  console.log('default common js export2')
}
module.exports['named'] = () => {
  console.log('named common js export2')
}




// standard node require way to import
```
</td></tr>
<tr><td colspan="2">The <em>CommonJS</em> can be required by other <em>CommonJS</em> modules in the standard <code>require</code> way.</td></tr>
</table>


<table>
<tr><th colspan="2">Default importing of CommonJS module works by assigning the default export to the default import and named exports as its properties.</th></tr>
<tr><td>

<details>
<summary>Show Compiled Version</summary>

```js
e/2.jsx? does not exist, and index.jsx? file is not found in e/2
```
</details>
</td>
<td>

```js
requiring a cjs from cjs:
{ [Function: a] named: [Function] }
requiring a common js from ecma:
{ [Function: b] named: [Function] }
```
</td></tr>
</table>


