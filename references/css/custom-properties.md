# Custom properties (`--*`)

> Properties whose names start with `--`, holding values that `var()` reads.

Source: https://skathi.land/css/custom-properties/

- Kind: Property (Values and units)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Properties/--*

## Behavior

- Unregistered custom properties inherit. `var(--name, fallback)` uses its fallback when the property is missing or invalid.
- A matching state rule can change a custom property for the element and its descendants. `getComputedStyle(element).getPropertyValue("--name")` returns the value for the current state.

## Examples

### Change a button and its SVG gradient on hover

Give the SVG stop the gradient-stop class. It inherits the hovered button's accent, while the button animates its background.

```css
.button {
  --accent: #384c75;
  background-color: var(--accent);
  transition: background-color 150ms ease-out;
}
.button:hover { --accent: #557dc7; }
.button .gradient-stop { stop-color: var(--accent); }
```

### Override tokens for one region

A `.panel` inside `.sidebar` takes the darker surface; one elsewhere keeps the root's.

```css
:root {
  --surface: #202225;
  --text: #e3e5e8;
}
.sidebar {
  --surface: #1b1d21;
}
.panel {
  background-color: var(--surface);
  color: var(--text);
}
```

### Hand a measured size from script to CSS

```vue
<script setup lang="ts">
import { onMounted, ref } from "vue";

const header = ref<HTMLElement>();
const page = ref<HTMLElement>();

onMounted(() => {
  const height = header.value?.getBoundingClientRect().height ?? 48;
  page.value?.style.setProperty("--header-h", height + "px");
});
</script>

<template>
  <div ref="page" class="page">
    <header ref="header" class="page-header">Inbox</header>
    <main class="page-body" />
  </div>
</template>

<style>
.page-body {
  height: calc(100% - var(--header-h, 48px));
}
</style>
```

## Edge cases

- `--name: initial` leaves the property unset, so `var(--name, 1)` takes its fallback.
- `--name: inherit`, `unset` and `revert` all take the parent's value.
- `CSS.supports()` answers `true` for any custom property whose value has no `;`.

## Related

- [var()](function-var.md)
- [:hover](pseudo-hover.md)
- [@property](at-property.md)
