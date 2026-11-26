# BroadcastChannel

> Sends messages to every listener on a named channel.

Source: https://skathi.land/web-platform/broadcast-channel/

- Kind: Interface (Language and scheduling)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- MDN: https://developer.mozilla.org/docs/Web/API/BroadcastChannel

## Behavior

- Messages are delivered within the app.

## Examples

### Tell every open view that the user signed out

The sender does not receive its own message; every other channel object with the same name does.

```ts
import { useRouter } from "vue-router";

const session = new BroadcastChannel("session");

export function signOut() {
  localStorage.removeItem("token");
  session.postMessage({ type: "signed-out" });
}

export function useSignOutRedirect() {
  const router = useRouter();
  const view = new BroadcastChannel("session");
  view.onmessage = (e: MessageEvent<{ type: string }>) => {
    if (e.data.type === "signed-out") void router.push("/sign-in");
  };
  return view;
}
```

### Close a channel when its component unmounts

```vue
<script setup lang="ts">
import { onBeforeUnmount, ref } from "vue";

const theme = ref("light");
const channel = new BroadcastChannel("theme");
channel.addEventListener("message", (e) => (theme.value = e.data));

onBeforeUnmount(() => channel.close());
</script>

<template>
  <div class="preview" :class="theme">Preview</div>
</template>
```

## Edge cases

- The value is cloned once when posted, and each receiver gets its own copy on the next pump, never synchronously.
- A value that cannot be cloned throws a `DataCloneError` from `postMessage`; a closed channel throws an `InvalidStateError`.
- A channel closed before the message is delivered receives nothing.
- Components in an `<SkWindow>` share the app's one runtime, so channels there reach the main window. A second process of the app does not receive them.
