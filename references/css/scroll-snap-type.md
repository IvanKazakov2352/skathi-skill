# scroll-snap-type

> Makes a scroll container snap to positions on its children.

Source: https://skathi.land/css/scroll-snap-type/

- Kind: Property (Scrolling)
- Status in Skathi: Supported since 0.4.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Properties/scroll-snap-type

## Behavior

- Wheel, touchpad and touch scrolling snap once the gesture and its momentum stop; a notched wheel moves at least to the next snap position.
- A scrollbar drag or track click snaps on release.
- Arrow keys, Page Up, Page Down and Space scroll the focused element's scroll container to a snap position in that direction; Home and End to the nearest one at the edge.
- `scrollTo()`, `scrollBy()`, `scrollIntoView()` and writes to `scrollTop` and `scrollLeft` land on a snap position, gliding there when smooth.
- After a layout change, such as a resize or new content, the container goes back to the element it was snapped to.

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `x, y, block, inline, both` | Supported | 0.4.0 |  |
| `mandatory` | Supported | 0.4.0 |  |
| `proximity` | Supported | 0.4.0 | Snaps within a third of the snapport of a snap position. |
| `none` | Supported | 0.4.0 |  |
| `x mandatory` | Supported | 0.4.0 |  |
| `both proximity` | Supported | 0.4.0 |  |

## Examples

### A carousel that always rests on a centred slide

```css
.carousel {
  display: flex;
  overflow-x: auto;
  scroll-snap-type: x mandatory;
}
.slide {
  flex: 0 0 80%;
  scroll-snap-align: center;
}
```

### A list that snaps to a row only when it stops near one

```css
.history {
  height: 100%;
  overflow-y: auto;
  scroll-snap-type: y proximity;
}
.history > .day {
  scroll-snap-align: start;
}
```

## Edge cases

- Snap positions come from the container's descendants whose nearest scroll container it is; a nested scroll container is itself a snap area, but its children are not.
- A snap area longer than the snapport can be scrolled through freely; the container snaps again past its edges.
- With `mandatory`, the container snaps on its first layout too.
- A snap glide uses the same curve as `scrollTo({ behavior: "smooth" })`, and the user scrolling again stops it.
- A finger pan snaps when the finger lifts. A fling is aimed at the snap position nearest to where it would have stopped, the end of the box included, and starts at the speed that coasts exactly there, so a nearer position makes a slower, shorter fling; when that position is behind the fling, the box glides there instead. A finger touching down anywhere in the window stops a fling or a snap glide a touch started; a `scrollTo()` or `scrollIntoView()` glide goes on.

## Limitations

- With `both`, each axis picks its snap position on its own, so the two can come from different elements.
- The `scrollsnapchange` and `scrollsnapchanging` events are not fired.

## Related

- [scroll-snap-align](scroll-snap-align.md)
- [scroll-snap-stop](scroll-snap-stop.md)
- [scroll-padding](scroll-padding.md)
- [scroll-margin](scroll-margin.md)
