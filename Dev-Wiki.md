# Dev Wiki

## Setup
todo

## Workflow
todo

## Code Style
Refer to [JavaScript Standard Style](https://standardjs.com/).

If you use Webstorm, you can setup by following [this article](https://blog.jetbrains.com/webstorm/2017/04/using-javascript-standard-style/).

## Code Utils
Use [Lodash/fp](https://github.com/lodash/lodash/wiki/FP-Guide) instead of Lodash, Ramda or Underscore.

## React Utils
Use [Recompose](https://github.com/acdlite/recompose) to build React components with HOCs.

## How to write React component?
Write stateless ui component first, then use Recompose to add traits and features.

Customized traits should be written as HOCs(https://facebook.github.io/react/docs/higher-order-components.html) and composed into components using Recompose.

## File Naming
The files of React component should be named with capitalization style (e.g. HomePage.js).

Other dirs and files should be named with underline style (e.g. file_utils.js).