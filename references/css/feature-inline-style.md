# Inline styles and `element.style`

> Declarations in an element's `style` attribute or set from script through `element.style`.

Source: https://skathi.land/css/feature-inline-style/

- Kind: Feature (Stylesheets)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported

## Examples

### Position a context menu where the user right-clicked

```vue
<script setup lang="ts">
import { ref } from "vue";

const menu = ref<{ x: number; y: number } | null>(null);

function open(event: MouseEvent) {
  menu.value = { x: event.clientX, y: event.clientY };
}
</script>

<template>
  <div class="canvas" @contextmenu.prevent="open">
    <ul v-if="menu" class="menu" :style="{ left: menu.x + 'px', top: menu.y + 'px' }">
      <li>Copy</li>
      <li>Paste</li>
    </ul>
  </div>
</template>
```

### Override a rule from script with important priority

`getPropertyPriority` answers `"important"` here, and `removeProperty` returns the value it removed.

```ts
const panel = document.querySelector<HTMLElement>(".inspector")!;

panel.style.setProperty("width", "320px", "important");
panel.style.setProperty("--panel-accent", "#4f8cff");

panel.style.getPropertyPriority("width");
panel.style.removeProperty("width");
```

## Edge cases

- Assigning a value that ends in `!important` through a property (`el.style.width = "10px !important"`) is ignored; use `setProperty(name, value, "important")`.
- Assigning `null` or `""` removes the declaration; assigning `undefined` changes nothing.
- `el.style["--accent"] = value` sets the custom property, with an advisory, because a browser ignores it; `setProperty("--accent", value)` works in both.
- `cssText` and the `style` attribute read back values as written: `#f00` is not re-spelled, a shorthand is not expanded (after `margin: 0`, `el.style.marginTop` reads `""`), and a value the engine rejected is still listed.
- An array value in `:style` (`{ display: ["-webkit-box", "flex"] }`) keeps the last entry the engine accepts.
