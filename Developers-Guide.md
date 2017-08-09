Installation Requirements
==========================

Dependencies to build and run server
-------------------------------------

crowi-plus requires following tools.

- node.js
- npm
- yarn

It is recommended to use node.js version manager like [nodebrew](https://github.com/hokaccha/nodebrew) or [nodist](https://github.com/marcelklehr/nodist).

### Versions confirmed to work

```bash
$ node -v
v6.11.2

$ npm -v
4.6.1

$ yarn --version
0.27.5
```

Required Middleware
--------------------


Configuration
==============


Build Issues
=============

Building `node-sass` fail
--------------------------

### *NOTE: For Windows Users*

Depending on environment, you may get such an error outputs:

```
(snip)

ERROR in ./node_modules/css-loader!./node_modules/sass-loader/lib/loader.js!./resource/css/crowi.scss
Module build failed: Error: Missing binding C:\Users\Someone\dev\crowi-plus\node_modules\node-sass\vendor\win32-x64-48\binding.node
Node Sass could not find a binding for your current environment: Windows 64-bit with Node.js 6.x
Found bindings for the following environments:
  - Windows 32-bit with Node.js 6.x
This usually happens because your environment has changed since running `npm install`.
Run `npm rebuild node-sass --force` to build the binding for your current environment.
    at module.exports (C:\Users\Someone\dev\crowi-plus\node_modules\node-sass\lib\binding.js:15:13)

(snip)
```

In order to solve this problem, it is necessary to rebuild `node-sass` package, which requires python 2.7.
The most easiest way is to install [windows-build-tools](https://github.com/felixrieseberg/windows-build-tools) globally.

```bash
yarn global add windows-build-tools
npm rebuild node-sass --force
```
