# ErrorEvent

> The event dispatched for a script error, with its message, source and location.

Source: https://skathi.land/web-platform/error-event/

- Kind: Interface (Language and scheduling)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- MDN: https://developer.mozilla.org/docs/Web/API/ErrorEvent
- [Rust source](https://github.com/argon-chat/redjs/blob/master/redjs/src/webapi/report_error.rs)

## Syntax

```ts
interface ErrorEvent extends Event {
    readonly message: string;
    readonly filename: string;
    readonly lineno: number;
    readonly colno: number;
    readonly error: unknown;
}
new ErrorEvent(type: string, eventInitDict?: EventInit & { message?: string; error?: unknown; }): ErrorEvent
```

## Behavior

- Uncanceled errors reach the host's error report.

## Examples

### Send reported errors to your crash reporter

```ts
addEventListener("error", (e: ErrorEvent) => {
  void fetch("https://crash.example.com/report", {
    method: "POST",
    body: JSON.stringify({
      message: e.message,
      file: e.filename,
      line: e.lineno,
      stack: e.error instanceof Error ? e.error.stack : null,
    }),
  });
});
```

## Edge cases

- A constructed `ErrorEvent` has `error` set to `null` unless the init dictionary gives one.
- `lineno` and `colno` are truncated to whole numbers: `colno: 4.9` reads `4`.
- Reading `message` from an object that is not an `ErrorEvent` throws a `TypeError`.
- A `ResizeObserver` loop error arrives as an `ErrorEvent` with the message `ResizeObserver loop completed with undelivered notifications.`

## Types

### EventInit

```ts
interface EventInit {
    bubbles?: boolean;
    cancelable?: boolean;
    composed?: boolean;
}
```

## Related

- [reportError](report-error.md)
- [onerror](onerror.md)
