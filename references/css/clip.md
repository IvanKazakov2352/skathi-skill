# clip

> Clips an absolutely positioned element to a rectangle; superseded by `clip-path`.

Source: https://skathi.land/css/clip/

- Kind: Property (Effects)
- Status in Skathi: Partial since 0.2.0
- Platforms: Windows: partial, macOS: partial, Linux: partial
- Deprecated on the web.
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Properties/clip

## Behavior

- Only the empty rect of the visually-hidden idiom.

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `rect()` | Partial | 0.2.0 | Only the empty rect of the visually-hidden idiom. |
| `rect(0, 0, 0, 0)` | Supported | 0.2.0 |  |
| `rect(0, 10px, 10px, 0)` | Unsupported | 0.2.0 | Not applied by the app stylesheet mapper. |

## Examples

### Hide a label visually

```css
.visually-hidden {
  position: absolute;
  width: 1px;
  height: 1px;
  overflow: hidden;
  clip: rect(0 0 0 0);
  white-space: nowrap;
}
```

## Edge cases

- Any `rect()` whose top equals its bottom or whose left equals its right counts as empty, so `rect(1px, 1px, 1px, 1px)` works too.
- An empty rect hides the element as `visibility: hidden` does.

## Limitations

- Only the empty `rect()` of the visually-hidden idiom works.

## Related

- [clip-path](clip-path.md)
