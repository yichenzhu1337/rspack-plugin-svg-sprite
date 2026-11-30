# rspack-plugin-svg-sprite

⭐ Featured in the [Rspack ecosystem](https://rspack.rs/guide/start/ecosystem#community-plugins) community plugins.

Turn the SVG files you import into one SVG sprite, in [Rspack](https://rspack.rs/), [Rsbuild](https://rsbuild.rs/) and webpack 5. A drop-in replacement for [`svg-sprite-loader`](https://github.com/JetBrains/svg-sprite-loader), which does not run on Rspack.

[![version](https://npmx.dev/api/registry/badge/version/rspack-plugin-svg-sprite)](https://npmx.dev/package/rspack-plugin-svg-sprite)
[![downloads](https://npmx.dev/api/registry/badge/downloads/rspack-plugin-svg-sprite)](https://npmx.dev/package/rspack-plugin-svg-sprite)
[![CI](https://github.com/yichenzhu1337/rspack-plugin-svg-sprite/actions/workflows/ci.yml/badge.svg)](https://github.com/yichenzhu1337/rspack-plugin-svg-sprite/actions/workflows/ci.yml)
[![license](https://npmx.dev/api/registry/badge/license/rspack-plugin-svg-sprite)](https://github.com/yichenzhu1337/rspack-plugin-svg-sprite/blob/main/LICENSE)

**[Documentation](https://yichenzhu1337.github.io/rspack-plugin-svg-sprite/docs/)** · **[Live demo](https://yichenzhu1337.github.io/rspack-plugin-svg-sprite/)** · **[Try it on StackBlitz](https://stackblitz.com/github/yichenzhu1337/rspack-plugin-svg-sprite/tree/main/starters/stackblitz)**

- **Inline mode** (default): symbols go into a hidden `<svg>` in the page. No plugin needed.
- **Extract mode**: symbols go into one external `.svg` file that the browser caches.
- **Same API as `svg-sprite-loader`**: same options and the same `{ id, viewBox, url, content }` export, so your components don't change.
- Typed, zero runtime dependencies, tested on Rspack 1 and 2, Rsbuild 1 and 2, and webpack 5.

## Install

```bash
npm install rspack-plugin-svg-sprite -D
```

## Usage

```js
// rspack.config.js (the same rule works in webpack 5)
module.exports = {
  module: {
    rules: [
      {
        test: /\.svg$/,
        type: 'javascript/auto',
        loader: 'rspack-plugin-svg-sprite/loader',
        options: { symbolId: '[name]' },
      },
    ],
  },
};
```

`type: 'javascript/auto'` is required. Without it, the bundler's built-in asset handling takes the `.svg` files and no sprite is built.

```jsx
import home from './icons/home.svg';
// home → { id: 'home', viewBox: '0 0 24 24', url: '#home', content: '<symbol …>' }

<svg viewBox={home.viewBox} aria-hidden="true">
  <use href={home.url} />
</svg>;
```

For TypeScript, add `"types": ["rspack-plugin-svg-sprite/client"]` to `compilerOptions` in `tsconfig.json`.

## Extract mode

Set `extract: true` and add the plugin to write every symbol into one file:

```js
// rspack.config.js
const { SvgSpritePlugin } = require('rspack-plugin-svg-sprite');

module.exports = {
  module: {
    rules: [
      {
        test: /\.svg$/,
        type: 'javascript/auto',
        loader: 'rspack-plugin-svg-sprite/loader',
        options: { extract: true, symbolId: 'icon-[name]', spriteFilename: 'sprites/icons.svg' },
      },
    ],
  },
  plugins: [new SvgSpritePlugin({ plainSprite: true })],
};
```

`icon.url` then points into that file, for example `/sprites/icons.svg#icon-home`.

## Rsbuild

The Rsbuild plugin adds the loader rule, `type: 'javascript/auto'` and, in extract mode, `SvgSpritePlugin`:

```js
// rsbuild.config.js
const { pluginSvgSprite } = require('rspack-plugin-svg-sprite/rsbuild');

module.exports = {
  plugins: [pluginSvgSprite({ symbolId: 'icon-[name]', extract: true })],
};
```

## Migrating from svg-sprite-loader

```diff
// rspack.config.js
-const SpriteLoaderPlugin = require('svg-sprite-loader/plugin');
+const { SvgSpritePlugin } = require('rspack-plugin-svg-sprite');

module.exports = {
  module: {
    rules: [
      {
        test: /\.svg$/,
+       type: 'javascript/auto',
-       loader: 'svg-sprite-loader',
+       loader: 'rspack-plugin-svg-sprite/loader',
        options: {
          symbolId: 'icon-[name]',
+         // Add extract: true if you were using extract mode
        },
      },
    ],
  },
  plugins: [
-   new SpriteLoaderPlugin(),
+   new SvgSpritePlugin(), // Only needed for extract mode
  ],
};
```

Your component code stays the same. The [migration guide](https://yichenzhu1337.github.io/rspack-plugin-svg-sprite/docs/migrating) also covers moving from `asset/resource`.

## Documentation

- [Options](https://yichenzhu1337.github.io/rspack-plugin-svg-sprite/docs/options): every loader, plugin and Rsbuild option with its default
- [Inline vs extract mode](https://yichenzhu1337.github.io/rspack-plugin-svg-sprite/docs/modes): which one to choose
- [Frameworks](https://yichenzhu1337.github.io/rspack-plugin-svg-sprite/docs/frameworks): React, Vue, Next.js
- [Troubleshooting](https://yichenzhu1337.github.io/rspack-plugin-svg-sprite/docs/faq) and [known limitations](https://yichenzhu1337.github.io/rspack-plugin-svg-sprite/docs/faq#known-limitations)
- [Compatibility](https://yichenzhu1337.github.io/rspack-plugin-svg-sprite/docs/getting-started#compatibility): tested bundler versions, CommonJS and ESM, TypeScript
- [Alternatives](https://yichenzhu1337.github.io/rspack-plugin-svg-sprite/docs/migrating#alternatives): how this compares with SVGR and others
- [Examples](examples/): runnable React and Vue apps
- [llms.txt](https://yichenzhu1337.github.io/rspack-plugin-svg-sprite/docs/llms.txt) for AI agents

## License

[MIT](LICENSE). Contributions are welcome: see [CONTRIBUTING.md](CONTRIBUTING.md).
