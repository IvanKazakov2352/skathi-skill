# MessageChannel

> A pair of connected ports for passing messages between contexts.

Source: https://skathi.land/web-platform/message-channel/

- Kind: Interface (Language and scheduling)
- Status in Skathi: Supported since 0.12.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- MDN: https://developer.mozilla.org/docs/Web/API/MessageChannel
- [Rust source](https://github.com/argon-chat/redjs/blob/master/redjs/src/webapi/messaging.rs)

## Syntax

```ts
interface MessageChannel<First = unknown, Second = unknown> {
    readonly port1: MessagePort<First, Second>;
    readonly port2: MessagePort<Second, First>;
}
new MessageChannel<First = unknown, Second = unknown>(): MessageChannel<First, Second>
```

## Behavior

- Works on the page and in workers. A port transferred to a worker or from one keeps the messages already queued for it.
- A port holds its messages until `start()` is called or `onmessage` is set.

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

### StructuredSerializeOptions

```ts
interface StructuredSerializeOptions {
    transfer?: Transferable[];
}
```

### Transferable

```ts
type Transferable = ArrayBuffer | MessagePort | ImageBitmap;
```

## Related

- [Web Workers](web-workers.md)
- [SharedWorker](shared-worker.md)
- [BroadcastChannel](broadcast-channel.md)
