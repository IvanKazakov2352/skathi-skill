# appCapture.setPendingSource()

> Stores the screen or window the user picked, for the next `getDisplayMedia()` call to capture.

Source: https://skathi.land/app-api/capture-set-pending-source/

- Kind: Method (Screen capture)
- Status in Skathi: Partial since 0.2.0
- Platforms: Windows: partial, macOS: partial, Linux: partial
- Skathi only: not part of the web platform. A browser does not have it, and code that uses it fails there.
- Editions: Desktop only. [Editions](../guides/editions.md)

## Syntax

```ts
appCapture.setPendingSource(sourceId: string, includeAudio?: boolean): boolean
```

| Parameter | Type | Description |
| --- | --- | --- |
| `sourceId` | `string` | An `id` from `getSources()`: `screen:<number>` or `window:<number>`. |
| `includeAudio` (optional) | `boolean` | Ask for system audio with it. Default: `false`. |

Returns: `true`.

## Behavior

- The choice replaces any earlier one and is cleared by a reload.
- It only records the choice: the capture itself is done by `navigator.mediaDevices.getDisplayMedia()`.

## Examples

### Hand the picked source to the capture

```ts
import { appCapture } from "skathi:app";

export function choose(sourceId: string, withAudio: boolean): void {
  appCapture.setPendingSource(sourceId, withAudio);
}
```

## Edge cases

- An ID that is not `screen:` or `window:` followed by digits throws a `TypeError`.

## Limitations

- Skathi has no `getDisplayMedia()` of its own yet. The stored choice is read by an implementation that a program embedding Skathi provides.

## Related

- [appCapture.getSources()](capture-get-sources.md)
- [appCapture](app-capture.md)
