## Compilation with webpack

* `package.json` `scripts`
* `webpack-dev-server.config.js`, `webpack-hot-dev-server.config.js`, `webpack-production.config.js`
* `make-webpack-config.js`

## React and jsx

* `react` via `npm` => `package.json`
* `jsx-loader` => `make-webpack-config.js` `loaders`

## react-router

* `react-router` via `npm` => `package.json`
* Client-Side
  * `config/app.jsx`
  * 1. `Router.run` 2. `chargeStores` with timeout 3. `React.render`
* Prerendering
  * `config/prerender.jsx`
  * 1. `Router.run` 2. `chargeStores 3. `React.renderToString` 4. generate HTML

## Stylesheets

* Loaders configured in `make-webpack-config.js`
* Development
  * `style-loader`
* Production
  * `ExtractTextPlugin` => `[name].css`
  * in additional chunks: `style-loader`
* Prerendering
  * `null-loader`

## Embedded resources

* `url-loader` and `file-loader` configured in `make-webpack-config.js`

## Developement server

* `webpack-dev-server` in `package.json`
* Hot Module Replacement
  * see `react-hot-loader`
  * `style-loader` replaces CSS

