# <SkWindow> el

> The pop-out's root element, to use as a `<Teleport>` target.

Source: https://skathi.land/window-api/sk-window-el/

- Kind: Exposed member (Pop-out windows)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. A browser does not have it, and code that uses it fails there.

## Syntax

```ts
el: Ref<SkWindowTarget | null>
```

## Behavior

- It is set at mount, before `@open`.
- In Svelte, read it with `bind:el`.

## Examples

### Move an existing panel into a pop-out

Write the `<Teleport>` before the `<SkWindow>` it targets.

```vue
<script setup lang="ts">
import { computed, ref } from "vue";
import { SkWindow, type SkWindowTarget } from "@skathi-native/runtime";

const popped = ref(false);
const win = ref<{ el: SkWindowTarget | null } | null>(null);
const target = computed(() => win.value?.el ?? null);
</script>

<template>
  <Teleport :to="target" :disabled="!popped || !target">
    <section class="layers-panel"><slot /></section>
  </Teleport>
  <button @click="popped = !popped">{{ popped ? "Dock" : "Pop out" }}</button>
  <SkWindow v-if="popped" ref="win" title="Layers" @close="popped = false" />
</template>
```

## Related

- [<SkWindow>](sk-window.md)
- [<SkWindow> mapFromMain()](sk-window-map-from-main.md)
