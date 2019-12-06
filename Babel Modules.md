 Since _Compiler_`v20190709`, the modules imports from _Babel_ have been working semi-correctly, because although it is possible to compile a _Babel_-transpiled module with _Closure Compiler_, the compatibility between the two is not ensured for default exports.

_The following source code is used in the example on this page._

<table>
<tr><th>Source (<a href="https://github.com/a-la/fixture-babel/blob/master/src/index.js">@a-la/fixture-babel</a>)</th></tr>
<tr><td>

```js
/**
 * A function that returns `erte`.
 */
const erte = () => {
  return 'erte'
}

/**
 * A function that returns `c`.
 * @param {string} input
 */
export const c = (input) => {
  return 'c' + (input ? `-${input}` : '')
}

/**
 * A function that returns `b`.
 * @param {number} times
 */
export const b = (times) => {
  return 'b' + (times ? `-${times}` : '')
}

export default erte
```
</td></tr>
<tr><th>Babel-<a href="https://github.com/a-la/fixture-babel/blob/master/build/index.js">compiled</a></th></tr>
<tr><td>

<details>
<summary>Show Code</summary>

```js
"use strict";

Object.defineProperty(exports, "__esModule", {
  value: true
});
exports.default = exports.b = exports.c = void 0;

/**
 * A function that returns `erte`.
 */
const erte = () => {
  return 'erte';
};
/**
 * A function that returns `c`.
 * @param {string} input
 */


const c = input => {
  return 'c' + (input ? `-${input}` : '');
};
/**
 * A function that returns `b`.
 * @param {number} times
 */


exports.c = c;

const b = times => {
  return 'b' + (times ? `-${times}` : '');
};

exports.b = b;
var _default = erte;
exports.default = _default;
```
</details>
</td></tr>
</table>

 Because of how [CommonJS Compatibility](CommonJS-Compatibility) is implemented, all _RequireJS_ modules will only make accessible a single default object, without named exports.

<table>
<tr><th colspan="2">
<em>The script to import Babel-compiled modules in ES6 Code is now:</em>
</th></tr>
<tr><td>

```js
import erte from '@fixture/babel'

console.log(erte.default())
console.log(erte.c(''))
console.log(erte.b(''))
```
</td>
<td>

- ✅ Do import a single default object.
- ⛔️ Do NOT import named exports.
</td></tr>
</table>

Although it's impossible to use such code with _Babel_ runtime, the code above can be compiled using _Google Closure Compiler_.

<table>
<tr><th colspan="2"><em>Command & Warnings</em></th></tr>
<tr><td colspan="2">

<pre>java -jar /Users/zavr/node_modules/google-closure-compiler-java/compiler.jar \
--compilation_level ADVANCED --language_out ECMASCRIPT_2018 --formatting \
PRETTY_PRINT --process_common_js_modules --package_json_entry_names module,main \
--entry_point e/b.js --externs node_modules/@externs/nodejs/v8/global.js \
--externs node_modules/@externs/nodejs/v8/global/buffer.js --externs \
node_modules/@externs/nodejs/v8/nodejs.js
Modules: b/i.js
Running Google Closure Compiler 20190929<a id="_ind1" href="#_ind1"><img src="wiki/.documentary/indicatrix.gif"></a>
b/i.js:6: WARNING - [JSC_TYPE_MISMATCH] assignment to property b of module$b$i.default
found   : undefined
required: function(?): ?
exports.default = exports.b = exports.c = void 0;
                  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

b/i.js:6: WARNING - [JSC_TYPE_MISMATCH] assignment to property c of module$b$i.default
found   : undefined
required: function(string): ?
exports.default = exports.b = exports.c = void 0;
                              ^^^^^^^^^^^^^^^^^^

0 error(s), 2 warning(s), 94.4% typed
</pre>
</td></tr>
<tr><td colspan="2">The command generates some warnings, but no errors.</td></tr>
</table><table>
<tr><th colspan="2"><em>The generated code and output</em></th></tr>
<tr><td>

```js
'use strict';
var a = {};
Object.defineProperty(a, "__esModule", {value:!0});
a.default = a.a = a.b = void 0;
a.b = b => "c" + (b ? `-${b}` : "");
a.a = b => "b" + (b ? `-${b}` : "");
a.default = () => "erte";
console.log(a.default());
console.log(a.b(""));
console.log(a.a(""));
```

</td><td>

```js
erte
c
b
```
</td></tr>
<tr><td colspan="2">Trying to execute the output produces the correct result. OK, but what happens when we actually try to execute such program with <code>@babel/register</code>? This is needed for testing and development.</td></tr>
<tr><td>

```ts
MacBook:fixture-babel zavr$ node erte
erte/erte.js:7
console.log(_build.default.default());
                                  ^

TypeError: _build.default.default is not a function
    at Object.<anonymous> (erte/erte.js:3:13)
    at Module._compile (module.js:653:30)
    at Module._compile (pirates/index.js:99:24)
    at Module._extensions..js (module.js:664:10)
    at Object.newLoader [as .js] (pirates/index.js:104:7)
    at Module.load (module.js:566:32)
    at tryModuleLoad (module.js:506:12)
    at Function.Module._load (module.js:498:3)
    at Module.require (module.js:597:17)
    at require (internal/module.js:11:18)
```
</td><td>

**Conclusion**
- [ ] No IDE support, e.g., VS Code does not infer `.default` property.
- [ ] No development environment, because _Babel_-runtime will throw on trying to access the `.default` property.

</td></tr>
<tr><td colspan="2">Because of referring to the default import as <code>.default</code>, the compatibility with <em>Babel</em> is broken for default imports. Therefore, it's better to use <a href="https://github.com/a-la/alamode/"><em>ÀLaMode</em></a> for transpilation which is compatible with Closure Compiler.</td></tr>
</table>

---

To see what happens when trying to import `{ named }` exports, refer to the example below.
```js
import erte, { c, b } from '@fixture/babel'

console.log(erte())
console.log(c())
console.log(b())
```

<table>
<tr><th><em>Command & Generated JS</em></th></tr>
<tr><td>

<pre>java -jar /Users/zavr/node_modules/google-closure-compiler-java/compiler.jar \
--compilation_level ADVANCED --language_out ECMASCRIPT_2018 --formatting \
PRETTY_PRINT --process_common_js_modules --package_json_entry_names module,main \
--entry_point e/1.js --externs node_modules/@externs/nodejs/v8/global.js \
--externs node_modules/@externs/nodejs/v8/global/buffer.js --externs \
node_modules/@externs/nodejs/v8/nodejs.js
Modules: b/i.js
Running Google Closure Compiler 20190929<a id="_ind0" href="#_ind0"><img src="wiki/.documentary/indicatrix.gif"></a>
</pre>
</td></tr>
<tr><td><code>depack e/1 -c -a -p --process_common_js_modules</code>
<strong>stderr</strong></td></tr>
<tr><td>

```js
Exit code 2
e/1.js:1: ERROR - [JSC_DOES_NOT_HAVE_EXPORT] Requested module does not have an export "b".
import erte, { c, b } from '../b/i'
^

e/1.js:1: ERROR - [JSC_DOES_NOT_HAVE_EXPORT] Requested module does not have an export "c".
import erte, { c, b } from '../b/i'
^

2 error(s), 0 warning(s)

```
</td></tr>
<tr><td><strong>stdout</strong>

<code>&lt;EMPTY&gt;</code></td></tr>
</table>

The named import syntax on _CommonJS_ modules is not supported unless there is an ECMA6 version of the script which will be detected by static analysis in the `module` field of the _package.json_ file. Thus it's a good idea to publish the module also with the build for the compiler to include the source code of the package in another package being built.


