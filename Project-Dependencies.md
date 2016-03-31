This page seeks to document all the dependencies / tools used by our project along with the reason(s) why they are being used. 

_These dependencies are pulled in via our [package.json](https://github.com/DSpace-Labs/angular2-ui-prototype/blob/master/package.json)._

* Core dependencies (`dependencies` in `package.json`):
  * [`angular2`](https://angular.io/) - UI framework (obviously)
  * [`angular2-universal-preview`](https://github.com/angular/universal) (Angular Universal) - Provides server-side Javascript rendering (i.e. "universal" or isomorphic javascript) for Angular 2
  * `angular2-websocket`
  * `express`
  * `jquery`
  * `preboot`
  * `rxjs`
  * `zone.js`
* Development dependencies (`devDependencies` in `package.json`):
  * `bootstrap-loader`
  * `bootstrap-sass`
  * `bootstrap-sass-loader`
  * `commander`
  * `concurrently`
  * `css-loader`
  * `file-loader`
  * `http-proxy`
  * `node-sass`
  * [`nodemon`](http://nodemon.io/) - used to automatically restart the server when source code changes. See also our [nodemon.json](https://github.com/DSpace-Labs/angular2-ui-prototype/blob/master/nodemon.json) for configuration.
  * `resolve-url-loader`
  * `rimraf`
  * `sass-loader`
  * `ssl-root-cas`
  * `style-loader`
  * `ts-loader`
  * [`typescript`](http://www.typescriptlang.org/) - We use the TypeScript language to build all UI components. See also our [[TypeScript Guidelines]] and our [tsconfig.json](https://github.com/DSpace-Labs/angular2-ui-prototype/blob/master/tsconfig.json) configuration file.
  * [`typings`](https://github.com/typings/typings) - Manages / pulls in all third-party TypeScript definitions. See also our [typings.json](https://github.com/DSpace-Labs/angular2-ui-prototype/blob/master/typings.json) for configuration.
  * `url-loader`
  * [`webpack`](https://webpack.github.io/docs/configuration.html)
  * `webpack-dev-server`
  * `webpack-merge`
  * `ws`