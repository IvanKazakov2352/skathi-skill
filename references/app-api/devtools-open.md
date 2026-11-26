# appDevtools.open()

> Opens the inspector on the main window, as F12 does.

Source: https://skathi.land/app-api/devtools-open/

- Kind: Method (Devtools)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. A browser does not have it, and code that uses it fails there.

## Syntax

```ts
appDevtools.open(): boolean
```

Returns: `true` when an inspector was opened or brought to the front.

## Behavior

- It goes through the same path as F12: a second call brings the open inspector to the front instead of opening another.
- It works when the F12 key is turned off with `SK_DEVTOOLS_KEY=off`.

## Examples

### A Help menu item

```vue
<script setup lang="ts">
import { appDevtools } from "skathi:app";
</script>

<template>
  <button v-if="appDevtools.available" @click="appDevtools.open()">Open inspector</button>
</template>
```

## Edge cases

- With the devtools off, it prints an advisory that says to call `enable()` first, and returns `false`.

## Limitations

- In a build without devtools (`sk publish` without `"publishDevtools": true`), `available` is `false`, `isEnabled()` and `open()` return `false`, and `enable()` returns `false` with an advisory. Code that calls them needs no check.

## Related

- [appDevtools.enable() / disable()](devtools-enable.md)
- [appDevtools](app-devtools.md)
