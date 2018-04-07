Below is the design system’s basic structure. The system’s pieces are split into `Tokens`, `Elements`, `Patterns` and `Templates` as explained in the [Terminology section](https://github.com/viljamis/vue-design-system/wiki/Terminology).

There’s also `Styles` directory which includes generic `functions`, `mixins` and `variables` that you might need. Currently, there’s for example a set of functions that can create tints and shades out of colors defined in `Tokens`.

`Assets` directory is meant for any static files like for example icons, fonts and similar.

`Router` maps `Templates` to the routes and lets vue-router know when and where to render them.

Finally, `docs` includes any custom content that is shown in the living system documentation.

```bash
├─ src
│   ├─ tokens
│   ├─ elements
│   ├─ patterns
│   ├─ templates
│   ├─ styles
│   ├─ router
│   ├─ utils
│   ├─ assets
│   │   └─ icons
│   ├─ App.vue
│   ├─ ExampleComponent.vue
│   ├─ main.js
│   └─ system.js
├─ docs
│   ├─ components
│   └─ utils
├─ config
├─ test
│   └─ unit
└─ build
```