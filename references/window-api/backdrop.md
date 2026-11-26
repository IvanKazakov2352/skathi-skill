# appWindow.backdrop

> Reads or sets the material drawn behind the main window's transparent content, such as Mica or Acrylic.

Source: https://skathi.land/window-api/backdrop/

- Kind: Property (Main window)
- Status in Skathi: Partial since 0.2.0
- Platforms: Windows: supported, macOS: partial, Linux: partial
- Skathi only: not part of the web platform. A browser does not have it, and code that uses it fails there.

## Syntax

```ts
appWindow.backdrop: "mica" | "mica-alt" | "acrylic" | "transparent" | "none"
```

## Behavior

- The getter returns the resolved name: set `blur` and read `acrylic`.
- On Windows before build 22621, `mica` and `mica-alt` fall back to `acrylic` with an advisory, and read back as `acrylic`.
- An unknown name changes nothing and prints an advisory.
- It is kept while fullscreen suspends it. `backdropchange` fires when it changes.
- It applies to the main window only. A pop-out draws its own `backdrop` prop.

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `mica` | Supported | 0.2.0 | The default. Tinted by the desktop wallpaper. |
| `mica-alt` | Supported | 0.2.0 | A stronger Mica tint, for tabbed windows. `tabbed` is accepted as a synonym. |
| `acrylic` | Supported | 0.2.0 | A blur of what is behind the window. `blur` is accepted as a synonym. |
| `transparent` | Partial | 0.2.0 | No material; the desktop shows through. On Linux it depends on the compositor. |
| `none` | Supported | 0.2.0 | An opaque window. `opaque` is accepted as a synonym. |

## Examples

### Let the user pick the window material

```vue
<script setup lang="ts">
import { appWindow } from "skathi:app";

const materials = ["mica", "mica-alt", "acrylic", "none"];
</script>

<template>
  <label>
    Window material
    <select :value="appWindow.backdrop" @change="appWindow.backdrop = ($event.target as HTMLSelectElement).value">
      <option v-for="m in materials" :key="m" :value="m">{{ m }}</option>
    </select>
  </label>
</template>
```

## Edge cases

- The material shows only where the app's own background is transparent.

## Limitations

- On macOS, `mica`, `mica-alt` and `acrylic` all draw the same behind-window blur; the getter still returns the name asked for.
- On Linux, `mica`, `mica-alt` and `acrylic` draw an opaque fill (`#202020` dark, `#f3f3f3` light), and `effectiveBackdrop` reads `none`.

## Related

- [appWindow.effectiveBackdrop](effective-backdrop.md)
- [backdropchange](event-backdropchange.md)
- [window.backdrop](config-window-backdrop.md)
- [<SkWindow backdrop>](sk-window-backdrop.md)
- [appWindow.theme](theme.md)
