# appWindow.title

> Reads or sets the main window's title, the same text as `document.title`.

Source: https://skathi.land/window-api/title/

- Kind: Property (Main window)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. A browser does not have it, and code that uses it fails there.

## Syntax

```ts
appWindow.title: string
```

## Behavior

- The getter returns the text with whitespace collapsed and trimmed. The OS receives the text as written.
- The initial value is `window.title` from `sk.config.json`, or `"Skathi"`.
- It is reactive, unlike `document.title`.

## Examples

### Show the open document in the title

```vue
<script setup lang="ts">
import { watchEffect } from "vue";
import { appWindow } from "skathi:app";

const props = defineProps<{ fileName: string; dirty: boolean }>();

watchEffect(() => {
  appWindow.title = (props.dirty ? "• " : "") + props.fileName + " - Writer";
});
</script>

<template>
  <slot />
</template>
```

## Edge cases

- There is no event when the title changes.

## Related

- [document.title](document-title.md)
- [window.title](config-window-title.md)
- [<SkWindow title>](sk-window-title.md)
