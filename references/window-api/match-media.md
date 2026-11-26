# window.matchMedia()

> Evaluates a media query against the main window and reports changes to its result.

Source: https://skathi.land/window-api/match-media/

- Kind: Function (Main window)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- MDN: https://developer.mozilla.org/docs/Web/API/Window/matchMedia

## Syntax

```ts
window.matchMedia(query: string): MediaQueryList
```

| Parameter | Type | Description |
| --- | --- | --- |
| `query` | `string` | A media query, such as `(prefers-color-scheme: dark)`. |

Returns: A `MediaQueryList` with `matches`, `media`, `onchange`, `addListener` and `removeListener`.

## Behavior

- It uses the same evaluator as `@media`, against the main window, also from code in a pop-out.
- Inside a `resize` handler, it already answers for the new size.
- A query the evaluator cannot run answers `false` and prints an advisory. See [matchMedia](../web-platform/match-media.md).

## Examples

### Switch to a compact layout below 700 px

```vue
<script setup lang="ts">
import { onUnmounted, ref } from "vue";

const narrow = matchMedia("(max-width: 700px)");
const compact = ref(narrow.matches);
const update = (e: MediaQueryListEvent) => (compact.value = e.matches);
narrow.addEventListener("change", update);
onUnmounted(() => narrow.removeEventListener("change", update));
</script>

<template>
  <div :class="compact ? 'layout-compact' : 'layout-wide'"><slot /></div>
</template>
```

## Edge cases

- Every list ever created is kept and re-evaluated each frame. Create them once, not in a loop.

## Related

- [change (MediaQueryList)](event-change.md)
- [resize](event-resize.md)
- [appWindow.theme](theme.md)
- [@media (display-mode)](display-mode.md)
