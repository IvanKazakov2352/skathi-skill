# text-overflow

> Sets how text that overflows its box is signalled, for example with an ellipsis.

Source: https://skathi.land/css/text-overflow/

- Kind: Property (Typography and text)
- Status in Skathi: Partial since 0.2.0
- Platforms: Windows: partial, macOS: partial, Linux: partial
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Properties/text-overflow

## Behavior

- `clip` cannot undo an earlier ellipsis.

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `ellipsis` | Supported | 0.2.0 |  |
| `clip` | Partial | 0.2.0 | Cannot undo an earlier ellipsis. |
| `a custom string` | Not planned | 0.2.0 |  |

## Examples

### Truncate a long file name in a list row

```css
.file-row {
  display: flex;
  gap: 8px;
}

.file-row .name {
  min-width: 0;
  white-space: nowrap;
  overflow: hidden;
  text-overflow: ellipsis;
}
```

## Edge cases

- On a single line, spaces and ASCII punctuation just before the cut are dropped, so the line ends in `draft…`, not `draft,…`.
- `text-shadow` shadows the ellipsis too.
- With `line-clamp`, the ellipsis ends the last allowed line.

## Related

- [line-clamp](line-clamp.md)
- [white-space](white-space.md)
- [overflow](overflow.md)
