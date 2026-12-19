# @media (device-height)

> Tests the height of the output device's screen.

Source: https://skathi.land/css/media-device-height/

- Kind: Media feature (Media features)
- Status in Skathi: Supported since 0.4.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Deprecated on the web.
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/At-rules/@media/device-height

## Behavior

- The height of the monitor the window is on, in CSS pixels: `screen.height`.

## Examples

### Taller previews on tall monitors

```css
@media (min-device-height: 1400px) {
  .preview {
    height: 480px;
  }
}
```

## Limitations

- Use absolute lengths, `em` or `rem`. Media queries use the initial 16px font size.

## Related

- [@media (height)](media-height.md)
- [@media (device-width)](media-device-width.md)
