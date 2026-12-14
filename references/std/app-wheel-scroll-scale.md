# app.wheelScrollScale

> How far a mouse-wheel notch scrolls the app, as a multiple of a browser's distance.

Source: https://skathi.land/std/app-wheel-scroll-scale/

- Kind: Object (skathi:app)
- Status in Skathi: Supported since 0.7.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. A browser has no such module, and an import of it fails there.
- In workers: Not in a worker: importing it there stops the build. Use it on the page and send the worker what it needs. [Workers](../guides/workers.md)
- [Rust source](https://github.com/argon-chat/skathi/blob/master/crates/sk-app/src/stdlib/app.rs)

## Syntax

```ts
import { app } from "skathi:app";

app.wheelScrollScale: number
```

Returns: The scale now in use: `"input": { "wheelScrollScale" }` from `sk.config.json` at start, else `1`, until the app sets another.

## Behavior

- At `1` a notch scrolls what it does in a browser: 100 px at Windows' default of 3 lines to scroll, 40 px per line on macOS, 120 px on Linux.
- It scales scroll containers, `<textarea>` and `<sk-editor>`, and takes effect at the next notch, in every window.
- `WheelEvent.deltaX` and `deltaY` are not scaled: a `wheel` listener sees a browser's deltas whatever the scale. Touchpad scrolling, already in pixels, is not scaled either.
- A value is kept between `0.1` and `10`.

## Examples

### A scroll speed slider

```vue
<script setup lang="ts">
import { ref } from "vue";
import { app } from "skathi:app";

const speed = ref(app.wheelScrollScale);

function onInput() {
  app.wheelScrollScale = speed.value;
}
</script>

<template>
  <label>
    Scroll speed
    <input type="range" min="0.5" max="3" step="0.25" v-model.number="speed" @input="onInput" />
  </label>
</template>
```

## Edge cases

- A value that is not a finite number above 0 (`0`, `-1`, `NaN`, `Infinity`, a string) throws a `TypeError` and the scale stays as it was.
- A value above `10` is stored as `10`, one below `0.1` as `0.1`; reading it back gives the stored value.

## Related

- [app](app.md)
