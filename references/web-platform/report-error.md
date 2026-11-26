# reportError

> Reports an error to the global error handlers as if it were uncaught.

Source: https://skathi.land/web-platform/report-error/

- Kind: Function (Language and scheduling)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- MDN: https://developer.mozilla.org/docs/Web/API/Window/reportError

## Behavior

- Uncanceled errors reach the host's error report.

## Examples

### Report a failed autosave without stopping the loop

Each failure reaches your `error` listeners and the host's error log, and the next draft is still saved.

```ts
export async function autosaveAll(drafts: { id: string; save(): Promise<void> }[]) {
  for (const draft of drafts) {
    try {
      await draft.save();
    } catch (e) {
      reportError(e);
    }
  }
}
```

## Edge cases

- The `error` event is dispatched synchronously, before `reportError` returns.
- The event's `message` is prefixed with `Uncaught `, for example `Uncaught TypeError: boom`.
- Calling `preventDefault()` on the event, or returning `true` from `onerror`, keeps the error out of the host's log.
- Calling it with no argument throws a `TypeError`.

## Related

- [ErrorEvent](error-event.md)
- [onerror](onerror.md)
