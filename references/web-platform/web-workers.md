# Web Workers

> Runs a script in a background thread (`Worker`).

Source: https://skathi.land/web-platform/web-workers/

- Kind: API (Language and scheduling)
- Status in Skathi: Supported since 0.12.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- MDN: https://developer.mozilla.org/docs/Web/API/Worker

## Behavior

- `new Worker(new URL("./w.ts", import.meta.url), { type: "module" })` and Vite's `?worker`, `?worker&url` and `?worker&inline` imports. The build bundles each worker, with what it imports, into one script; a module worker keeps top-level `await` and `import.meta.url`. See [Workers](../guides/workers.md).
- Each worker is a thread with a JavaScript VM of its own. A message is a structured clone; `ArrayBuffer`, `MessagePort` and `ImageBitmap` can be transferred instead.
- A worker has the web APIs that need no window: `fetch`, `WebSocket`, `XMLHttpRequest`, `indexedDB`, streams, `crypto`, `ImageBitmap`, timers and the rest. A worker can start workers of its own.
- A worker has WebGPU without a canvas: `navigator.gpu`, a device of its own, compute and render passes to textures. See [WebGPU in a worker](../guides/workers.md#webgpu-in-a-worker).
- A worker file imports the `skathi:` modules that need no window (`binary`, `collections`, `encoding`, `ffi`, `fs`, `gpu`, `image`, `memory`, `network`, `numeric`, `os`, `process`, `runtime`, `text`, `time`, `toml`, `units`), `.toml` files and `.slang` shaders. See [Skathi modules in a worker](../guides/workers.md#skathi-modules-in-a-worker).
- `terminate()` stops a worker even inside a loop that never yields. An error the worker does not handle reaches its `Worker` as an `ErrorEvent`, then the app's error report.
- In an AOT build on Windows, each worker the build bundles runs from a native image of its own.

## Limitations

- A worker has no DOM, `localStorage`, clipboard, Web Audio, canvas, `OffscreenCanvas` or native modules. Importing `skathi:app`, `serial` or another module that is only on the page stops the build.
- A worker's script is a file of the app, a `blob:` URL or a `data:` URL. A network URL throws a `SecurityError`.
- Starting a worker takes about 50 to 60 ms, and an idle worker holds about 18 MB. At most 32 run at once; further ones start as others end.
- No `SharedArrayBuffer` shared between workers, no `Atomics.wait`, and streams cannot be transferred.

## Types

### AddEventListenerOptions

```ts
interface AddEventListenerOptions extends EventListenerOptions {
    once?: boolean;
    passive?: boolean;
    signal?: AbortSignal;
}
```

### DedicatedWorkerGlobalScopeEventMap

```ts
interface DedicatedWorkerGlobalScopeEventMap<Receive = unknown> extends WorkerGlobalScopeEventMap {
    message: MessageEvent<Receive>;
    messageerror: MessageEvent;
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

### WorkerEventMap

```ts
interface WorkerEventMap<Receive = unknown> {
    message: MessageEvent<Receive>;
    messageerror: MessageEvent;
    /** An `ErrorEvent` for an error the worker did not handle; a plain `Event` when its script did not load. */
    error: ErrorEvent | Event;
}
```

### WorkerGlobalScope

```ts
interface WorkerGlobalScope extends EventTarget {
    readonly self: WorkerGlobalScope;
    /** The worker's own URL: what relative URLs, `fetch()` and `importScripts()` resolve against. */
    readonly location: WorkerLocation;
    readonly navigator: WorkerNavigator;
    /** Returning `true` keeps the error from reaching the `Worker` object. */
    onerror: ((message: string, filename: string, lineno: number, colno: number, error: unknown) => unknown) | null;
    onunhandledrejection: ((ev: PromiseRejectionEvent) => unknown) | null;
    onrejectionhandled: ((ev: PromiseRejectionEvent) => unknown) | null;
    /** Runs classic scripts in order, synchronously. A module worker throws a `TypeError`. */
    importScripts(...urls: (string | URL)[]): void;
    addEventListener<K extends keyof WorkerGlobalScopeEventMap>(type: K, listener: (ev: WorkerGlobalScopeEventMap[K]) => unknown, options?: boolean | AddEventListenerOptions): void;
    addEventListener(type: string, listener: ((ev: Event) => unknown) | null, options?: boolean | AddEventListenerOptions): void;
    removeEventListener<K extends keyof WorkerGlobalScopeEventMap>(type: K, listener: (ev: WorkerGlobalScopeEventMap[K]) => unknown, options?: boolean | EventListenerOptions): void;
    removeEventListener(type: string, listener: ((ev: Event) => unknown) | null, options?: boolean | EventListenerOptions): void;
}
```

### WorkerOptions

```ts
interface WorkerOptions {
    /** `"module"` keeps module semantics: top-level `await` and `import.meta.url`, and no `importScripts()`. */
    type?: WorkerType;
    /** The worker's `self.name`, also shown in front of its console lines. */
    name?: string;
}
```

## Related

- [SharedWorker](shared-worker.md)
- [MessageChannel](message-channel.md)
- [BroadcastChannel](broadcast-channel.md)
