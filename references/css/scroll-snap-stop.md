# scroll-snap-stop

> Sets whether a snapping scroll container may scroll past an element's snap position.

Source: https://skathi.land/css/scroll-snap-stop/

- Kind: Property (Scrolling)
- Status in Skathi: Supported since 0.4.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Properties/scroll-snap-stop

## Behavior

- `always` stops wheel, touchpad, arrow-key and paging scrolls; Home, End, scrollbar drags and scripts pass it.

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `normal` | Supported | 0.4.0 |  |
| `always` | Supported | 0.4.0 |  |

## Examples

### Stop at every page of an onboarding flow

```css
.pages {
  display: flex;
  overflow-x: auto;
  scroll-snap-type: x mandatory;
}
.page {
  flex: 0 0 100%;
  scroll-snap-align: start;
  scroll-snap-stop: always;
}
```

## Related

- [scroll-snap-type](scroll-snap-type.md)
- [scroll-snap-align](scroll-snap-align.md)
