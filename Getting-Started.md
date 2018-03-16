## Overview

There’re a few ways to use Vue Design System with your applications:

* The recommended way is to keep Vue Design System separate from your applications and use the system library via NPM (as a private dependency).
* If you have *only* one application, you can also have everything inside the same project, since the docs and app logic are separated. This isn’t the recommended way though as it doesn’t scale as easily.
* For system prototyping and getting started I’m still recommending the above approach as it’s the fastest way to get started and doesn’t require much/any configuration. Once the system has matured enough, you can move onto using it as NPM dependency.
* Organizations that have more than just Vue.js based applications can benefit from Vue Design System as well. Tokens which store visual design attributes are universal and can be used on any platform.

## Getting Started

Get started by cloning the repo and installing dependencies:

```bash
git clone git@github.com:viljamis/vue-design-system.git
cd vue-design-system
npm install
```

Make sure that you also have the latest [Node.js](https://nodejs.org/en/) _(at least 8.2.1)_ installed.

After installing dependencies, you can start up and serve the playground at [http://localhost:8080](http://localhost:8080), by running the below command. This will also start up and serve the living documentation at [http://localhost:6060](http://localhost:6060).

```bash
npm start
```

Once you have the design system up and running the following resources should help you forward:

1. [Example Component](https://github.com/viljamis/vue-design-system/blob/master/src/ExampleComponent.vue)
2. [Terminology](https://github.com/viljamis/vue-design-system/wiki/terminology)
3. [Directory Structure](https://github.com/viljamis/vue-design-system/wiki/directory-structure)
4. [Naming of Things](https://github.com/viljamis/vue-design-system/wiki/naming-of-Things)
5. [Working With The System](https://github.com/viljamis/vue-design-system/wiki/working-with-the-system)
6. [Editing Living Documentation](https://github.com/viljamis/vue-design-system/wiki/editing-living-documentation)
7. [Spacing](https://github.com/viljamis/vue-design-system/wiki/spacing)
8. [Component Status](https://github.com/viljamis/vue-design-system/wiki/Component-Status)

If you still feel like the documentation is missing something and you can’t find an answer to your questions, please [file an issue](https://github.com/viljamis/vue-design-system/issues/new) so that we can improve the docs.

## Using Vue Design System in an existing project

The recommended way is to keep Vue Design System separate from your existing applications and use the design system library as private NPM dependency. See instructions below on how to release a new version of the system library.

Make sure read also the explanation about usage in [Overview](#overview) section.

## Using Design System as NPM dependency

To build your Design System for production with minification _(Allows the design system to be published and used as an NPM module):_

```bash
npm run build:system
```

This command will first create your tokens in json and scss formats and then build the design system library. Once done, you should see a list of assets created and their file sizes. With the default configuration this creates `system.js` and `system.css` under a directory called `system`.


## Build Design System’s playground for production

Build Vue.js app (playground) for production with minification:

```bash
npm run build
```

Build Vue.js app (playground) for production and view the bundle analyzer report:

```bash
npm run build --report
```

## Build Design System’s docs for production

Build styleguide for production:

```bash
npm run styleguide:build
```

## About Webpack

For more details on how Webpack works, check out the [Webpack guide](http://vuejs-templates.github.io/webpack/) and [docs for vue-loader](http://vuejs.github.io/vue-loader).