# PressureObserver

> Observes changes in CPU pressure for the visible application window.

Source: https://skathi.land/web-platform/pressure-observer/

- Kind: Interface (System integration)
- Status in Skathi: Partial since 0.7.0
- Platforms: Windows: partial, macOS: partial, Linux: partial
- Experimental on the web.
- MDN: https://developer.mozilla.org/docs/Web/API/PressureObserver
- [Rust source](https://github.com/argon-chat/skathi/blob/master/crates/sk-app/src/pressure_observer.rs)

## Syntax

```ts
interface PressureObserver {
    observe(source: PressureSource, options?: PressureObserverOptions): Promise<void>;
    unobserve(source: PressureSource): void;
    disconnect(): void;
    takeRecords(): PressureRecord[];
}
new PressureObserver(callback: (records: PressureRecord[], observer: PressureObserver) => void): PressureObserver
readonly PressureObserver.knownSources: readonly "cpu"[]
```

## Behavior

- Construct with a callback, then call `observe("cpu", { sampleInterval })`. Records contain `source`, `state` and a monotonic `time` in milliseconds. `takeRecords()` drains queued records. `unobserve("cpu")` and `disconnect()` stop observation.

## Limitations

- Observers run in the application window; a worker has no `PressureObserver`. Cross-origin permissions policies are outside this native window implementation.
- The only supported source is `cpu`. See [adaptive effects](../guides/adaptive-effects.md) for the platform signals and examples.

## Types

### PressureObserverOptions

```ts
interface PressureObserverOptions {
    sampleInterval?: number;
}
```

### PressureSource

```ts
type PressureSource = "cpu";
```

### PressureState

```ts
type PressureState = "nominal" | "fair" | "serious" | "critical";
```

## Related

- [navigator.getBattery](navigator-get-battery.md)
