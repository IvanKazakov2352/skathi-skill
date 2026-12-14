# @media (any-pointer)

> Tests the accuracy of any available pointing device.

Source: https://skathi.land/css/media-any-pointer/

- Kind: Media feature (Media features)
- Status in Skathi: Partial since 0.2.0
- Platforms: Windows: supported, macOS: partial, Linux: supported
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/At-rules/@media/any-pointer

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `fine` | Supported | 0.2.0 | Matches while a mouse is present, on Windows unless the device is used as a tablet. |
| `coarse` | Partial | 0.2.0 | Matches while a touch screen is present (Windows; Linux on Wayland). |
| `none` | Supported | 0.2.0 | Matches only with neither a mouse nor a touch screen. |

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

- `coarse` follows the same check as `navigator.maxTouchPoints`: a touch screen counts, a pen tablet does not.
- A touch screen plugged in or removed while the app runs changes the answer once the system reports the change.
- On Windows, `fine` does not match while the device is used as a tablet (see `pointer`).

## Limitations

- `coarse` never matches on macOS, whose touch input the host does not deliver.

## Related

- [@media (pointer)](media-pointer.md)
