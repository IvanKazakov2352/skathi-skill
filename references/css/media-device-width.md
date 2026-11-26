# @media (device-width)

> Tests the width of the output device's screen.

Source: https://skathi.land/css/media-device-width/

- Kind: Media feature (Media features)
- Status in Skathi: Supported since 0.4.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Deprecated on the web.
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/At-rules/@media/device-width

## Behavior

- The width of the monitor the window is on, in CSS pixels: `screen.width`. It updates when the window moves to another monitor.

## Examples

### A denser layout on small monitors

It tests the monitor, not the window: use `width` to follow the window's size.

```css
@media (max-device-width: 1366px) {
  .sidebar {
    width: 200px;
  }
}
```

## Edge cases

- Moving the window to a monitor of another size re-evaluates the query and fires `change` on a matching `matchMedia()` list.

## Limitations

- Only absolute lengths (`px`, `in`, `cm`, `mm`, `Q`, `pt`, `pc`) work; an `em` length drops the whole `@media` block.

## Related

- [@media (width)](media-width.md)
- [@media (device-height)](media-device-height.md)
