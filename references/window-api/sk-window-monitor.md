# <SkWindow monitor>

> Chooses which monitor a `cover="monitor"` pop-out covers.

Source: https://skathi.land/window-api/sk-window-monitor/

- Kind: Component prop (Pop-out windows)
- Status in Skathi: Partial since 0.2.0
- Platforms: Windows: supported, macOS: not planned, Linux: not planned
- Skathi only: not part of the web platform. A browser does not have it, and code that uses it fails there.

## Syntax

```ts
<SkWindow cover="monitor" :monitor="1" />
```

| Parameter | Type | Description |
| --- | --- | --- |
| `monitor` (optional) | `number` | A monitor index, from `0`, in the order Windows lists the monitors. Default: `the main window's monitor`. |

## Behavior

- Live: a change on a mounted `<SkWindow>` applies to the open window, shortly after the change.
- A shown cover window moves to the new monitor.
- An index with no monitor prints an advisory and uses the main window's monitor.
- It is ignored without `cover`.

## Examples

### A presenter view on the second monitor

```vue
<script setup lang="ts">
import { SkWindow } from "@skathi-native/runtime";

defineProps<{ slide: string }>();
const extended = screen.isExtended;
</script>

<template>
  <SkWindow v-if="extended" cover="monitor" :monitor="1" title="Presentation">
    <img :src="slide" class="slide" />
  </SkWindow>
</template>
```

## Edge cases

- The index is not related to `screen` or to any web API.

## Limitations

- On macOS and Linux, it does nothing.

## Related

- [<SkWindow cover>](sk-window-cover.md)
- [window.screen](screen.md)
