# SharedWorker

> A worker shared by several browsing contexts.

Source: https://skathi.land/web-platform/shared-worker/

- Kind: Interface (Language and scheduling)
- Status in Skathi: On hold
- Platforms: Windows: on hold, macOS: on hold, Linux: on hold
- MDN: https://developer.mozilla.org/docs/Web/API/SharedWorker

## Limitations

- On hold: an app's windows share one realm, so one `Worker` already serves all of them.
- A `?sharedworker` import or `new SharedWorker(new URL(…))` builds, and constructing it throws a `NotSupportedError`.

## Instead

Start a `Worker` and share it between the app's windows.

## Related

- [Web Workers](web-workers.md)
- [MessageChannel](message-channel.md)
- [BroadcastChannel](broadcast-channel.md)
