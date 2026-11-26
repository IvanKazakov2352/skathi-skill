# Custom elements

> Defines new HTML elements with their own behavior.

Source: https://skathi.land/web-platform/custom-elements/

- Kind: API (DOM and events)
- Status in Skathi: Not planned
- Platforms: Windows: not planned, macOS: not planned, Linux: not planned
- MDN: https://developer.mozilla.org/docs/Web/API/CustomElementRegistry

## Behavior

- A `customElements` registry exists, so code that probes it works: `get()` returns `undefined`, `getName()` returns `null`, and `define()` and `whenDefined()` fail with `NotSupportedError`. Svelte then sets attributes on `sk-*` tags as plain attributes.

## Examples

### Instead: register a reusable widget as a Vue component

`<RatingStars :value="4" />` then works in every template, with no element registry.

```ts
import { createApp } from "vue";
import App from "./App.vue";
import RatingStars from "./components/RatingStars.vue";

createApp(App).component("RatingStars", RatingStars).mount();
```

## Edge cases

- Vue's `defineCustomElement()` logs an advisory, and constructing the class it returns throws a `NotSupportedError`.

## Instead

Use Vue components.

## Related

- [Shadow DOM](shadow-dom.md)
