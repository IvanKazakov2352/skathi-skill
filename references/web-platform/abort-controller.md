# AbortController

> Signals cancellation to one or more operations.

Source: https://skathi.land/web-platform/abort-controller/

- Kind: Interface (Streams, binary data and encoding)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- MDN: https://developer.mozilla.org/docs/Web/API/AbortController
- [Rust source](https://github.com/argon-chat/redjs/blob/master/redjs/src/webapi/abort.rs)

## Syntax

```ts
interface AbortController {
    readonly signal: AbortSignal;
    abort(reason?: unknown): void;
}
new AbortController(): AbortController
```

## Examples

### Cancel a request when the view closes

```vue
<script setup lang="ts">
import { onMounted, onUnmounted, ref } from "vue";

const stats = ref<Record<string, number> | null>(null);
const controller = new AbortController();

onMounted(async () => {
  try {
    const res = await fetch("https://api.example.com/v1/stats", { signal: controller.signal });
    stats.value = await res.json();
  } catch (e) {
    if ((e as DOMException).name !== "AbortError") throw e;
  }
});
onUnmounted(() => controller.abort());
</script>
```

### Remove a group of listeners at once

```ts
const editorListeners = new AbortController();
window.addEventListener("keydown", onShortcut, { signal: editorListeners.signal });
window.addEventListener("resize", relayout, { signal: editorListeners.signal });

function closeEditor() {
  editorListeners.abort();
}
```

## Edge cases

- `abort()` with no argument sets `reason` to an `AbortError` DOMException. A second `abort()` changes nothing.
- Listeners added with `{ signal }` are removed before the `abort` event fires.
- Aborting a `fetch` in flight closes its socket at once.

## Related

- [AbortSignal](abort-signal.md)
