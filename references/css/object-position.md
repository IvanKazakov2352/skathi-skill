# object-position

> Sets where an image or video sits inside its box.

Source: https://skathi.land/css/object-position/

- Kind: Property (Generated content and lists)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Properties/object-position

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `center` | Supported | 0.2.0 |  |
| `10px 20%` | Supported | 0.2.0 |  |

## Examples

### Keep faces in frame when cropping a cover photo

```css
.cover-photo {
  width: 100%;
  height: 160px;
  object-fit: cover;
  object-position: center 25%;
}
```

### Pan a banner when its slide is focused

`object-position` interpolates, so the image pans across the box instead of jumping.

```css
.banner {
  object-fit: cover;
  object-position: left center;
  transition: object-position 600ms ease-in-out;
}
.banner.focused {
  object-position: right center;
}
```

## Edge cases

- A percentage is a share of the free space, the box minus the drawn image: `0%` lines up the left edges and `100%` the right edges. An offset such as `right 12px` measures from that edge.
- It interpolates in transitions, `@keyframes` and `element.animate()`; from an unset value it starts at the centred default.

## Related

- [object-fit](object-fit.md)
