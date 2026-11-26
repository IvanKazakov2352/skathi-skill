# <SkWindow ignoreMouseEvents>

> Lets every mouse event pass through the pop-out to the windows under it.

Source: https://skathi.land/window-api/sk-window-ignore-mouse-events/

- Kind: Component prop (Pop-out windows)
- Status in Skathi: Partial since 0.2.0
- Platforms: Windows: supported since 0.2.0, macOS: supported since 0.3.0, Linux: partial since 0.3.0
- Skathi only: not part of the web platform. A browser does not have it, and code that uses it fails there.

## Syntax

```ts
<SkWindow :ignore-mouse-events="true" />
```

| Parameter | Type | Description |
| --- | --- | --- |
| `ignoreMouseEvents` (optional) | `boolean` | `true` makes the window click-through. Default: ``false``. |

## Behavior

- Live: a change on a mounted `<SkWindow>` applies to the open window, shortly after the change.
- Clicks reach the windows of other apps under the pop-out.
- Like Electron's `setIgnoreMouseEvents(true)`.

## Examples

### Toggle click-through on a desktop widget

Keep the toggle in the main window: a click-through window cannot receive the click that unlocks it.

```vue
<script setup lang="ts">
import { ref } from "vue";
import { SkWindow } from "@skathi-native/runtime";

const locked = ref(true);
</script>

<template>
  <label><input type="checkbox" v-model="locked" /> Lock the widget</label>
  <SkWindow title="CPU" backdrop="transparent" always-on-top :ignore-mouse-events="locked" :bounds="{ width: 200, height: 120 }">
    <slot />
  </SkWindow>
</template>
```

## Limitations

- On Linux under X11, it does nothing. Under Wayland it works.

## Related

- [<SkWindow cover>](sk-window-cover.md)
- [<SkWindow focusable>](sk-window-focusable.md)
