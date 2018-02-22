[Vue Design System](https://github.com/viljamis/vue-design-system) is built on top of official [Vue.js](https://vuejs.org) project templates that are to provide opinionated, battery-included development tooling setups so that users can get started with actual app code as fast as possible.

Get started by cloning the repo and installing dependencies:

```bash
git clone git@github.com:viljamis/vue-design-system.git
cd vue-design-system
npm install
```

Make sure that you also have the latest [Node.js](https://nodejs.org/en/) _(at least 8.6.0)_ installed as Vue Design System uses ES7 features.

After installing dependencies, you can start up and serve the project at [http://localhost:8080](http://localhost:8080), by running the below command. This will also start up and serve the living documentation at [http://localhost:6060](http://localhost:6060).

```bash
npm start
```

Build Design System for production with minification _(After this step the system can be published as a private NPM module and imported ad an ES6 module):_

```bash
npm run build:system
```

Build the Vue App for production with minification:

```bash
npm run build
```

Build for production and view the bundle analyzer report:

```bash
npm run build --report
```

Build styleguide for production:

```bash
npm run styleguide:build
```

For a detailed explanation on how things work, check out the [Webpack guide](http://vuejs-templates.github.io/webpack/) and [docs for vue-loader](http://vuejs.github.io/vue-loader).