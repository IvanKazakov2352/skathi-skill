# @media (any-pointer)

> Tests the accuracy of any available pointing device.

Source: https://skathi.land/css/media-any-pointer/

- Kind: Media feature (Media features)
- Status in Skathi: Partial since 0.2.0
- Platforms: Windows: supported, macOS: partial, Linux: partial
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/At-rules/@media/any-pointer

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `fine` | Supported | 0.2.0 | Always matches. |
| `coarse` | Partial | 0.2.0 | Matches on Windows when a touch screen or pen digitizer is present. |
| `none` | Supported | 0.2.0 | Never matches. |

## Examples

### Enlarge hit targets when a touch screen is attached

```css
.toolbar button {
  min-height: 28px;
}

@media (any-pointer: coarse) {
  .toolbar button {
    min-height: 40px;
    padding: 0 14px;
  }
}
```

## Edge cases

- The digitizer check runs once, so a pen tablet plugged in later does not change the answer until the app restarts.

## Limitations

- `coarse` never matches on macOS and Linux, even with a touch screen.

## Related

- [@media (pointer)](media-pointer.md)
