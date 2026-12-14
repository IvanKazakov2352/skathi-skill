# EventSource

> Receives server-sent events over an HTTP connection.

Source: https://skathi.land/web-platform/event-source/

- Kind: Interface (Networking)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- MDN: https://developer.mozilla.org/docs/Web/API/EventSource
- [Rust source](https://github.com/argon-chat/redjs/blob/master/redjs/src/webapi/eventsource.rs)

## Instance members

| Kind | Members |
| --- | --- |
| Methods | `close` |
| Read-only properties | `url`, `withCredentials`, `readyState` |
| Writable properties | `onopen`, `onmessage`, `onerror` |

## Behavior

- Reconnects with `Last-Event-ID` and the server's `retry`.
- The stream is requested uncompressed.

## Examples

### Follow a build log with server-sent events

```vue
<script setup lang="ts">
import { onMounted, onUnmounted, ref } from "vue";

const lines = ref<string[]>([]);
const status = ref("connecting");
let source: EventSource | null = null;

onMounted(() => {
  source = new EventSource("https://ci.example.com/builds/812/log", { withCredentials: true });
  source.onopen = () => (status.value = "live");
  source.onerror = () => (status.value = source!.readyState === EventSource.CLOSED ? "stopped" : "reconnecting");
  source.addEventListener("line", (e) => lines.value.push((e as MessageEvent).data));
  source.addEventListener("done", () => source!.close());
});
onUnmounted(() => source?.close());
</script>

<template>
  <p class="status">{{ status }}</p>
  <p v-for="(line, i) in lines" :key="i" class="log-line">{{ line }}</p>
</template>
```

## Edge cases

- An `event:` field dispatches an event of that type, which only `addEventListener` hears; `onmessage` gets the events without one. An event with no `data:` line is not dispatched.
- A reply other than `200`, or with a type other than `text/event-stream`, fires `error` and closes the source for good (`readyState` 2).
- When the stream ends, `error` fires with `readyState` back at `CONNECTING`, and the source reconnects after 3 seconds unless the server sent `retry:`.
- `withCredentials: true` sends and stores cookies. Without it the request carries none.

## Related

- [WebSocket](web-socket.md)
