# onerror

> The global handler for the `error` event fired by uncaught script errors.

Source: https://skathi.land/web-platform/onerror/

- Kind: Event (Language and scheduling)
- Status in Skathi: Partial since 0.2.0
- Platforms: Windows: partial, macOS: partial, Linux: partial
- MDN: https://developer.mozilla.org/docs/Web/API/Window/error_event

## Syntax

```ts
onerror(...args: unknown[]): unknown
```

## Behavior

- Uncanceled errors reach the host's error report.

## Examples

### Show a banner for errors your code reports

Returning `true` marks the error as handled, so the host does not log it again.

```ts
import { ref } from "vue";

export const lastError = ref<string | null>(null);

window.onerror = (message, source, line, column, error) => {
  lastError.value = error instanceof Error ? error.message : String(message);
  return true;
};
```

## Edge cases

- It is called with the five HTML arguments `(message, source, lineno, colno, error)`, not with the event.
- An exception thrown inside `onerror` itself is logged as a listener error.

## Limitations

- Only `reportError` and the `ResizeObserver` loop error reach it. An exception thrown by an event listener, a timer, `requestAnimationFrame` or an idle callback goes to the host's error log instead.
- It runs after every listener added with `addEventListener("error", ...)`, wherever it was assigned.

## Related

- [reportError](report-error.md)
- [ErrorEvent](error-event.md)
