# AbortSignal

> The signal an `AbortController` passes to the operations it can cancel.

Source: https://skathi.land/web-platform/abort-signal/

- Kind: Interface (Streams, binary data and encoding)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- MDN: https://developer.mozilla.org/docs/Web/API/AbortSignal
- [Rust source](https://github.com/argon-chat/redjs/blob/master/redjs/src/webapi/abort.rs)

## Syntax

```ts
interface AbortSignal extends EventTarget {
    readonly aborted: boolean;
    readonly reason: unknown;
    onabort: ((ev: Event) => unknown) | null;
    throwIfAborted(): void;
}
new AbortSignal(): AbortSignal
AbortSignal.abort(reason?: unknown): AbortSignal
AbortSignal.timeout(milliseconds: number): AbortSignal
AbortSignal.any(signals: AbortSignal[]): AbortSignal
```

## Behavior

- `AbortSignal.timeout` and `AbortSignal.any` are supported.

## Examples

### Give an export a deadline and a cancel button

```ts
const cancel = new AbortController();
cancelButton.onclick = () => cancel.abort();
const signal = AbortSignal.any([cancel.signal, AbortSignal.timeout(15_000)]);
try {
  await fetch(exportUrl, { signal });
} catch (e) {
  if ((e as DOMException).name === "TimeoutError") showToast("The export took too long");
}
```

### Stop a long loop between steps

```ts
async function indexFiles(files: File[], signal: AbortSignal) {
  for (const file of files) {
    signal.throwIfAborted();
    await indexOne(file);
  }
}
```

## Edge cases

- `AbortSignal.timeout(ms)` aborts with a `TimeoutError` DOMException. A negative delay counts as 0.
- `AbortSignal.any` returns an already aborted signal when an input is aborted, with that input's reason. `AbortSignal.any([])` never aborts.
- Once a combined signal has aborted, later aborts of its other inputs do not change its `reason`.
- Passing anything but `AbortSignal`s to `AbortSignal.any` throws a `TypeError`.

## Related

- [AbortController](abort-controller.md)
