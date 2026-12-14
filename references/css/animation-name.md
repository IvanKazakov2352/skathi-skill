# animation-name

> Sets the `@keyframes` rules an element runs.

Source: https://skathi.land/css/animation-name/

- Kind: Property (Transitions and animations)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Properties/animation-name

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `none` | Supported | 0.2.0 |  |
| `spin` | Supported | 0.2.0 |  |

## Examples

### Shake a field after a failed save

Clearing the class on `animationend` removes the name, so the next failure adds it back and the shake starts again.

```vue
<script setup lang="ts">
import { ref } from "vue";
import { saveDraft } from "../drafts";

const failed = ref(false);

async function save() {
  failed.value = !(await saveDraft());
}
</script>

<template>
  <input class="title" :class="{ shake: failed }" @animationend="failed = false" />
  <button @click="save">Save</button>
</template>

<style scoped>
@keyframes shake {
  25% { transform: translateX(-6px); }
  75% { transform: translateX(6px); }
}
.title.shake {
  animation: shake 240ms ease-in-out;
}
</style>
```

### Swap enter and exit animations by state

A new name at the same position in the list starts a new animation, so each state change plays its own.

```css
@keyframes slide-in {
  from { transform: translateX(100%); }
}
@keyframes slide-out {
  to { transform: translateX(100%); }
}
.drawer[data-state="open"] {
  animation: slide-in 200ms ease-out;
}
.drawer[data-state="closed"] {
  animation: slide-out 160ms ease-in forwards;
}
```

## Edge cases

- Only a new name at a position in the list restarts an animation; changing its other longhands keeps it running.
- A name with no matching `@keyframes` runs nothing and gives an advisory in `sk dev`.
- `@keyframes` inside `@media` exist only in windows where the query matches; a popout is checked against its own viewport.
- `animation-name: none` cancels the running animations and fires `animationcancel` for each one that has not ended.

## Related

- [animation](animation.md)
