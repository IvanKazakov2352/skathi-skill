# scroll-behavior

> Sets whether programmatic and navigation scrolling is instant or smooth.

Source: https://skathi.land/css/scroll-behavior/

- Kind: Property (Scrolling)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Properties/scroll-behavior

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `smooth` | Supported | 0.2.0 |  |
| `auto` | Supported | 0.2.0 |  |

## Examples

### Glide to the newest message

```vue
<script setup lang="ts">
import { nextTick, ref } from "vue";

const messages = ref<string[]>([]);
const list = ref<HTMLElement | null>(null);

async function receive(text: string) {
  messages.value.push(text);
  await nextTick();
  list.value!.scrollTop = list.value!.scrollHeight;
}
</script>

<template>
  <div ref="list" class="messages">
    <p v-for="(text, i) in messages" :key="i">{{ text }}</p>
  </div>
</template>

<style scoped>
.messages {
  height: 360px;
  overflow-y: auto;
  scroll-behavior: smooth;
}
</style>
```

### Jump to the top without the glide

A `behavior` passed to the call overrides the box's `scroll-behavior`.

```ts
const messages = document.querySelector<HTMLElement>(".messages")!;

messages.scrollTo({ top: 0, behavior: "instant" });
```

## Edge cases

- It applies to the box being scrolled: a call with no `behavior`, or `behavior: "auto"`, glides when that box has `scroll-behavior: smooth`.
- A glide takes 150 to 500 ms, longer for a longer distance. Reading `scrollTop` during it returns the position so far, not the destination.
- A smooth `scrollBy()` during a glide adds to where the glide is going.
- An instant scroll of the same box, or the user scrolling it, stops the glide where it is.
