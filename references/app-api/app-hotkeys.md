# appHotkeys

> System-wide key and mouse-button chords that fire while another app has the focus, with a down and an up edge for push-to-talk.

Source: https://skathi.land/app-api/app-hotkeys/

- Kind: Property (Global hotkeys)
- Status in Skathi: Partial since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: not planned
- Skathi only: not part of the web platform. A browser does not have it, and code that uses it fails there.
- Editions: Desktop only. [Editions](../guides/editions.md)

## Syntax

```ts
import { appHotkeys } from "skathi:app";

appHotkeys.available: boolean
appHotkeys.setBindings(bindings: readonly HotkeyBinding[]): boolean
appHotkeys.onFired(listener: (event: HotkeyEvent) => void): () => void
appHotkeys.captureOnce(): Promise<HotkeyChord>
appHotkeys.cancelCapture(): void
appHotkeys.status(): HotkeyStatus
appHotkeys.requestAccessibility(): boolean
appHotkeys.restart(): boolean
```

## Behavior

- A low-level keyboard and mouse hook on Windows and a Quartz event tap on macOS watch every key. They start on the first `setBindings()` or `captureOnce()`, not at launch.
- Keys are Windows virtual-key codes on every platform, so a binding saved on one OS works on the other. See [HotkeyChord](hotkeys-chord.md).
- Events arrive in a later frame on the JS thread. Every `down` an app received gets its `up`, also when the bindings change, a capture starts, the hooks restart or the page reloads.
- A full reload drops the listeners and cancels a capture; the bindings stay with the host.
- `available` is `true` on Windows and macOS. Nothing in it is reactive.

## Examples

### Push to talk on F9

```ts
import { appHotkeys } from "skathi:app";

const F9 = 0x78;

export function pushToTalk(setTalking: (on: boolean) => void): () => void {
  appHotkeys.setBindings([{ id: "ptt", chord: { buttons: [{ device: 0, code: F9 }] } }]);
  return appHotkeys.onFired((event) => {
    if (event.id === "ptt") setTalking(event.phase === "down");
  });
}
```

## Limitations

- On macOS, the hooks need Accessibility access. Without it they do not start, and `status().error` says where to grant it; call `restart()` once it is granted.
- On Linux, `available` is `false`: the hooks cannot start, `status().error` says so, and `captureOnce()` rejects with "hotkeys are not running".

## Related

- [appHotkeys.setBindings()](hotkeys-set-bindings.md)
- [appHotkeys.onFired()](hotkeys-on-fired.md)
- [appHotkeys.captureOnce()](hotkeys-capture-once.md)
- [HotkeyChord](hotkeys-chord.md)
- [appHotkeys.status()](hotkeys-status.md)
