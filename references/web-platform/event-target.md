# EventTarget

> An object that can receive events and have listeners for them.

Source: https://skathi.land/web-platform/event-target/

- Kind: Interface (DOM and events)
- Status in Skathi: Partial since 0.2.0
- Platforms: Windows: partial, macOS: partial, Linux: partial
- MDN: https://developer.mozilla.org/docs/Web/API/EventTarget
- [Rust source](https://github.com/argon-chat/redjs/blob/master/redjs/src/webapi/events.rs)

## Syntax

```ts
interface EventTarget {
    addEventListener(type: string, listener: EventListenerOrEventListenerObject | null, options?: boolean | AddEventListenerOptions): void;
    removeEventListener(type: string, listener: EventListenerOrEventListenerObject | null, options?: boolean | EventListenerOptions): void;
    dispatchEvent(event: Event): boolean;
}
new EventTarget(): EventTarget
```

## Examples

### Give a download queue its own events

```ts
export class DownloadQueue extends EventTarget {
  private active = 0;

  async add(url: string) {
    this.active++;
    this.dispatchEvent(new CustomEvent("change", { detail: this.active }));
    try {
      await fetch(url);
    } finally {
      this.active--;
      this.dispatchEvent(new CustomEvent("change", { detail: this.active }));
    }
  }
}
```

### Remove a page's document listeners at once with an AbortSignal

```ts
export function holdSpaceToPan(setPanning: (on: boolean) => void) {
  const controller = new AbortController();
  const { signal } = controller;
  document.addEventListener("keydown", (e) => e.key === " " && setPanning(true), { signal });
  document.addEventListener("keyup", (e) => e.key === " " && setPanning(false), { signal });
  return () => controller.abort();
}
```

## Edge cases

- A listener added to `window` or `document` with an already aborted `signal` is never added.
- A listener that throws is reported to the host's error log and the other listeners still run.

## Limitations

- On an element, the `signal` option is ignored: aborting it leaves the listener in place, so call `removeEventListener`. On `window` and `document` it works.
- On an element, `addEventListener` with an all-lowercase name the host never delivers, such as `"beforeclose"`, adds nothing and logs an advisory. Name custom events with a dash, a dot or a capital, such as `"before-close"`.
- A template listener such as `@before-close` on a native element is dropped with an advisory. Add it with `addEventListener`, or use a component `emit`.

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

### EventListenerOrEventListenerObject

```ts
type EventListenerOrEventListenerObject = EventListener | EventListenerObject;
```

### WindowEventMap

```ts
interface WindowEventMap extends GlobalEventHandlersEventMap {
    beforeunload: Event;
    gamepadconnected: GamepadConnectionEvent;
    gamepaddisconnected: GamepadConnectionEvent;
    offline: Event;
    online: Event;
    pagehide: Event;
    unload: Event;
}
```

## Related

- [Event](event.md)
- [CustomEvent](custom-event.md)
- [UIEvent](ui-event.md)
- [MouseEvent](mouse-event.md)
- [PointerEvent](pointer-event.md)
- [KeyboardEvent](keyboard-event.md)
- [WheelEvent](wheel-event.md)
- [GestureEvent](gesture-event.md)
- [FocusEvent](focus-event.md)
- [InputEvent](input-event.md)
- [DragEvent](drag-event.md)
