# appDevtools.onChange()

> Calls a listener with the new state when `enable()` or `disable()` turns the devtools on or off.

Source: https://skathi.land/app-api/devtools-on-change/

- Kind: Method (Devtools)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. A browser does not have it, and code that uses it fails there.

## Syntax

```ts
appDevtools.onChange(listener: (enabled: boolean) => void): () => void
```

Returns: A function that removes the listener.

## Behavior

- It runs only on a real change, inside the `enable()` or `disable()` call that made it.
- The same function added twice runs once. A listener that throws prints an advisory; the others still run.

## Examples

### Keep a toggle in sync

```vue
<script setup lang="ts">
import { onUnmounted, ref } from "vue";
import { appDevtools } from "skathi:app";

const on = ref(appDevtools.isEnabled());
onUnmounted(appDevtools.onChange((enabled) => (on.value = enabled)));
</script>

<template>
  <label>
    <input type="checkbox" :checked="on" @change="on ? appDevtools.disable() : appDevtools.enable()" />
    Devtools
  </label>
</template>
```

## Edge cases

- Not a function throws a `TypeError`.

## Related

- [appDevtools.enable() / disable()](devtools-enable.md)
- [appDevtools](app-devtools.md)
