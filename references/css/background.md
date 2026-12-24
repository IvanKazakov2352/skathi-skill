# background

> Sets every background property, for one or several layers, in one declaration.

Source: https://skathi.land/css/background/

- Kind: Shorthand (Backgrounds and borders)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Properties/background

## Behavior

- Several layers are supported.

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `red` | Supported | 0.2.0 |  |
| `linear-gradient(red, blue)` | Supported | 0.2.0 |  |
| `mesh-gradient(2 2, red, blue, lime 0% 90%, white)` | Supported | 0.2.0 |  |

## Examples

### Cover a hero banner with an image

```css
.hero {
  height: 180px;
  border-radius: 12px;
  background: #1e293b url("images/hero.jpg") center / cover no-repeat;
}
```

### Darken an image under a caption

The first layer paints on top, so the gradient sits over the image.

```css
.album-cover {
  display: flex;
  align-items: flex-end;
  height: 220px;
  padding: 16px;
  color: white;
  background:
    linear-gradient(to top, rgb(0 0 0 / 0.7), transparent 60%),
    url("covers/album.jpg") center / cover no-repeat;
}
```

## Edge cases

- `transition: background` animates the background color and `mesh-gradient()` layers; other image and gradient layers snap to the new value.
- Once any layer is a `url()`, the whole stack is painted by an extra child box under the element's content, so gradient layers keep their place in the stack.

## Related

- [background-color](background-color.md)
- [background-image](background-image.md)
- [background-size](background-size.md)
- [background-repeat](background-repeat.md)
- [background-position](background-position.md)
- [background-clip](background-clip.md)
