# cross-fade()

> Blends two or more images at given transparencies.

Source: https://skathi.land/css/function-cross-fade/

- Kind: Function (Backgrounds and borders)
- Status in Skathi: Not planned
- Platforms: Windows: not planned, macOS: not planned, Linux: not planned
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Values/cross-fade

## Examples

### Instead: Tint a cover image

```css
.playlist-cover {
  height: 200px;
  background:
    linear-gradient(rgb(15 23 42 / 0.5), rgb(15 23 42 / 0.5)),
    url("covers/playlist.jpg") center / cover no-repeat;
}
```

## Instead

Write one `url()` or a standard gradient.

## Related

- [background-image](background-image.md)
