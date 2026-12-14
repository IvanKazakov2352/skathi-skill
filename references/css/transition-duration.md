# transition-duration

> Sets how long a transition takes.

Source: https://skathi.land/css/transition-duration/

- Kind: Property (Transitions and animations)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Properties/transition-duration

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `1s` | Supported | 0.2.0 |  |

## Examples

### Show a toast faster than it hides

The duration comes from the style being changed to, so the toast appears in 150 ms and fades out over 400 ms.

```vue
<script setup lang="ts">
import { ref } from "vue";

const visible = ref(false);
</script>

<template>
  <button @click="visible = !visible">Notify</button>
  <div class="toast" :class="{ visible }">Draft saved</div>
</template>

<style scoped>
.toast {
  opacity: 0;
  transition: opacity 400ms ease-in;
}
.toast.visible {
  opacity: 1;
  transition-duration: 150ms;
}
</style>
```

## Edge cases

- Lists cycle against `transition-property`: with three properties and `100ms, 200ms`, the third property gets `100ms`.
- `transition-duration` with no `transition-property` transitions `all`.
- A duration and a delay that add up to zero or less change the value at once, without a `transitionend`.
- `transitionend` reports the duration in seconds as `elapsedTime`, without the delay. It fires once per longhand, so `transition: padding` gives four events, each with its own `propertyName`.
- `transitionend` bubbles, so a listener on a list hears its rows' transitions; check `event.target`. `transitionrun`, `transitionstart` and `transitioncancel` are not fired.

## Related

- [transition](transition.md)
