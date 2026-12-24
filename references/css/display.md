# display

> Sets the kind of box an element generates and how its children are laid out.

Source: https://skathi.land/css/display/

- Kind: Property (Layout)
- Status in Skathi: Partial since 0.2.0
- Platforms: Windows: partial, macOS: partial, Linux: partial
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Properties/display

## Behavior

- Text and inline-level boxes between two blocks share lines: they wrap together at every break opportunity, whichever elements the words are in. The background, border and padding of an inline element continue from line to line, see `box-decoration-break`.
- `<canvas>`, `<video>`, `<iframe>`, `<lottie>`, `<sk-layer>` and `<sk-surface>` are blocks until `display` says otherwise, unlike the first three in a browser. Give one `display: inline-block` to set it in a line of text.
- `contents` and the table values lay out as `block`.

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `block` | Supported | 0.2.0 |  |
| `flex` | Supported | 0.2.0 |  |
| `grid` | Supported | 0.2.0 |  |
| `grid-lanes` | Supported | 0.14.0 | Experimental. Each item stacks in the shortest available lane. |
| `inline-grid-lanes` | Supported | 0.14.0 | Experimental. |
| `block grid-lanes` | Supported | 0.14.0 | Equivalent to grid-lanes. |
| `inline grid-lanes` | Supported | 0.14.0 | Equivalent to inline-grid-lanes. |
| `none` | Supported | 0.2.0 |  |
| `flow-root` | Partial | 0.2.0 | Lays out as `block`, so a child's margins still collapse through it; add `padding` or `overflow: hidden`. |
| `inline` | Partial | 0.2.0 | An inline element with a block inside it is laid out as a block. |
| `inline-block` | Supported | 0.2.0 |  |
| `inline-flex` | Supported | 0.2.0 |  |
| `inline-grid` | Supported | 0.2.0 |  |
| `list-item` | Partial | 0.2.0 | Laid out as a block; markers are drawn on `<li>` only. |
| `contents` | Not planned | 0.2.0 | Laid out as `block` without an advisory. |
| `table and the other table values` | Not planned | 0.2.0 | Laid out as blocks; build tables with grid or flex rows. |

## Examples

### Switch a file browser between list and grid views

```vue
<script setup lang="ts">
import { ref } from "vue";

const view = ref<"list" | "grid">("list");
</script>

<template>
  <button @click="view = view === 'list' ? 'grid' : 'list'">Toggle view</button>
  <div class="files" :class="view"><slot /></div>
</template>

<style scoped>
.files.list {
  display: flex;
  flex-direction: column;
}
.files.grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(120px, 1fr));
  gap: 8px;
}
</style>
```

### Hide a drawer while it is closed

```css
.drawer[data-open="false"] {
  display: none;
}
```

## Edge cases

- The `hidden` attribute hides an element only until a rule sets its `display`: `hidden` on a `.toolbar { display: flex }` element shows it.
- An element inside a `display: none` box refuses `focus()`.
