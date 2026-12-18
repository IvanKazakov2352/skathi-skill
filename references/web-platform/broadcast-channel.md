# BroadcastChannel

> Sends messages to every listener on a named channel.

Source: https://skathi.land/web-platform/broadcast-channel/

- Kind: Interface (Language and scheduling)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- MDN: https://developer.mozilla.org/docs/Web/API/BroadcastChannel
- [Rust source](https://github.com/argon-chat/redjs/blob/master/redjs/src/webapi/platform.rs)

## Syntax

```ts
interface BroadcastChannel<Message = unknown> extends EventTarget {
    readonly name: string;
    onmessage: ((ev: MessageEvent<Message>) => unknown) | null;
    onmessageerror: ((ev: MessageEvent) => unknown) | null;
    postMessage(message: Message): void;
    close(): void;
    addEventListener<K extends keyof MessagePortEventMap<Message>>(type: K, listener: (ev: MessagePortEventMap<Message>[K]) => unknown, options?: boolean | AddEventListenerOptions): void;
    addEventListener(type: string, listener: ((ev: Event) => unknown) | null, options?: boolean | AddEventListenerOptions): void;
    removeEventListener<K extends keyof MessagePortEventMap<Message>>(type: K, listener: (ev: MessagePortEventMap<Message>[K]) => unknown, options?: boolean | EventListenerOptions): void;
    removeEventListener(type: string, listener: ((ev: Event) => unknown) | null, options?: boolean | EventListenerOptions): void;
}
new BroadcastChannel<Message = unknown>(name: string): BroadcastChannel<Message>
```

## Behavior

- Messages reach every other open channel of the same name, in the app and in its workers of the same origin.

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
  view.onmessage = (e) => {
    const message = e.data as { type: string };
    if (message.type === "signed-out") void router.push("/sign-in");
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
channel.addEventListener("message", (e) => (theme.value = String(e.data)));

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
- Components in an `<SkWindow>` share the app's one runtime, so channels there reach the main window. The app's [workers](../guides/workers.md) of the same origin receive them too; a second process of the app does not.

## Types

### AddEventListenerOptions

```ts
interface AddEventListenerOptions extends EventListenerOptions {
    once?: boolean;
    passive?: boolean;
    signal?: AbortSignal;
}
```

### EventListenerOptions

```ts
interface EventListenerOptions {
    capture?: boolean;
}
```

### MessageEvent

```ts
interface MessageEvent<T = unknown> extends Event {
    readonly data: T;
    readonly origin: string;
    readonly lastEventId: string;
}
interface MessageEvent<T = unknown> extends Event {
    readonly data: T;
    readonly origin: string;
    readonly lastEventId: string;
    /** The ports the message transferred, in the order of its transfer list. */
    readonly ports: readonly MessagePort[];
}
new MessageEvent<T = unknown>(type: string, eventInitDict?: EventInit & { data?: T; origin?: string; }): MessageEvent<T>
```

### MessagePortEventMap

```ts
interface MessagePortEventMap<Receive = unknown> {
    message: MessageEvent<Receive>;
    messageerror: MessageEvent;
}
```

## Related

- [Web Workers](web-workers.md)
- [SharedWorker](shared-worker.md)
- [MessageChannel](message-channel.md)
