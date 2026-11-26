# PressureObserver

> Observes changes in CPU pressure for the visible application window.

Source: https://skathi.land/web-platform/pressure-observer/

- Kind: Interface (System integration)
- Status in Skathi: Partial since 0.7.0
- Platforms: Windows: partial, macOS: partial, Linux: partial
- Experimental on the web.
- MDN: https://developer.mozilla.org/docs/Web/API/PressureObserver

## Behavior

- Construct with a callback, then call `observe("cpu", { sampleInterval })`. Records contain `source`, `state` and a monotonic `time` in milliseconds. `takeRecords()` drains queued records. `unobserve("cpu")` and `disconnect()` stop observation.

## Limitations

- Observers run in the application window. Worker observers and cross-origin permissions policies are outside this native window implementation.
- The only supported source is `cpu`. See [adaptive effects](../guides/adaptive-effects.md) for the platform signals and examples.

## Related

- [navigator.getBattery](navigator-get-battery.md)
