# Preprocessors (`<style lang="scss">`, `less`, `stylus`)

> Style languages that compile to CSS, selected with the `lang` attribute of a `<style>` block.

Source: https://skathi.land/css/feature-preprocessors/

- Kind: Feature (Stylesheets)
- Status in Skathi: Partial since 0.7.0
- Platforms: Windows: partial, macOS: partial, Linux: partial

## Behavior

- Packaged Vue apps with a root Vite config use the app's installed style preprocessor.

## Examples

### Import compiled CSS for hot reload

Run `sass` (or `lessc`) on the source file before `sk dev` or `sk build`, and import its output.

```ts
import { createApp } from "vue";
import App from "./App.vue";
import "./styles/theme.compiled.css";

createApp(App).mount();
```

## Edge cases

- `sk dev` and packaged builds without a Vite config report SK5011 for preprocessor blocks.

## Limitations

- The native hot-reload builder and projects without a Vite config read the block as plain CSS.

## Instead

Import precompiled CSS when sharing styles with the hot-reload builder.
