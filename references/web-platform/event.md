# Event

> The base interface of every event dispatched in the DOM.

Source: https://skathi.land/web-platform/event/

- Kind: Interface (DOM and events)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- MDN: https://developer.mozilla.org/docs/Web/API/Event

## Examples

### Let a listener veto closing an editor

`dispatchEvent` returns `false` when a listener called `preventDefault()` on a cancelable event.

```ts
export function requestClose(editor: HTMLElement): boolean {
  const allowed = editor.dispatchEvent(new Event("before-close", { cancelable: true }));
  if (allowed) editor.remove();
  return allowed;
}

export function guardUnsaved(editor: HTMLElement, isDirty: () => boolean) {
  editor.addEventListener("before-close", (e) => {
    if (isDirty()) e.preventDefault();
  });
}
```

## Edge cases

- On an element, `addEventListener` with an all-lowercase name the host never delivers, such as `"beforeclose"`, registers nothing and logs an advisory. A name with a dash, a dot or a capital, such as `"before-close"`, is registered.
- A listener that throws does not stop the dispatch; the remaining listeners run and the error is rethrown from a microtask afterwards.
- Each input event from the host gets its own microtask checkpoint, so Vue has re-rendered before the next event's listeners run.
- `wheel`, `mousewheel`, `touchstart` and `touchmove` listeners on `window`, `document` or `<body>` are passive unless `passive: false` is given, so their `preventDefault()` does nothing.

## Related

- [CustomEvent](custom-event.md)
- [EventTarget](event-target.md)
- [UIEvent](ui-event.md)
- [MouseEvent](mouse-event.md)
- [PointerEvent](pointer-event.md)
- [KeyboardEvent](keyboard-event.md)
- [WheelEvent](wheel-event.md)
- [GestureEvent](gesture-event.md)
- [FocusEvent](focus-event.md)
- [InputEvent](input-event.md)
- [DragEvent](drag-event.md)
