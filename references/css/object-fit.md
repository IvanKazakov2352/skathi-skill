# object-fit

> Sets how an image or video is resized to fit its box.

Source: https://skathi.land/css/object-fit/

- Kind: Property (Generated content and lists)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Properties/object-fit

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `cover` | Supported | 0.2.0 |  |
| `contain` | Supported | 0.2.0 |  |

## Examples

### Crop avatars to a circle

`cover` fills the square and crops the longer side, so non-square photos are not stretched.

```css
.avatar {
  width: 40px;
  height: 40px;
  border-radius: 20px;
  object-fit: cover;
}
```

### Fill a video call tile edge to edge

```css
.call-tile video {
  width: 100%;
  height: 100%;
  object-fit: cover;
}
```

## Edge cases

- `<img>` and `<canvas>` default to `fill`, which stretches; `<video>` defaults to `contain`, as in HTML.
- `<lottie>` reads it too, and it wins over the element's `objectfit` attribute.
- Declared in a state rule such as `:hover`, it applies whatever the state, with an advisory.

## Related

- [object-position](object-position.md)
