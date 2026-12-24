# overscroll-behavior

> Sets what happens when scrolling reaches the edge of a scroll container: chain to the parent, bounce, or stop.

Source: https://skathi.land/css/overscroll-behavior/

- Kind: Shorthand (Scrolling)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Properties/overscroll-behavior

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `auto` | Supported | 0.2.0 |  |
| `contain` | Supported | 0.2.0 |  |
| `none` | Supported | 0.2.0 |  |

## Examples

### Keep a dropdown's scrolling from moving the page

When the list reaches its top or bottom, further wheel movement stops there instead of scrolling the page behind it.

```css
.menu-list {
  max-height: 240px;
  overflow-y: auto;
  overscroll-behavior: contain;
}
```

### Stop a horizontal carousel from chaining sideways

```css
.carousel {
  display: flex;
  overflow-x: auto;
  overscroll-behavior-x: contain;
}
```

## Edge cases

- `contain` and `none` behave the same: there is no bounce to suppress, and both keep the wheel from reaching an ancestor scroll box once this one is at its edge.
- A wheel or touchpad gesture locks to the axis it started on, and stays with the elements that were under the pointer when it began: a scroll box that arrives under a still pointer waits for the next gesture. A touchpad gesture that reports its phases ends with its momentum; any other ends after half a second without events, or when the pointer moves away.
- A finger pan locks to the axis it started on as well, and stays with the box it began scrolling for the whole gesture, fling included: the innermost box that can move that way, unless a box in between has `contain` or `none` on that axis, in which case nothing scrolls. When the box reaches its edge the pan and the fling stop there; there is no bounce.
- The two-value form, such as `overscroll-behavior: auto contain`, is dropped with an advisory; set `overscroll-behavior-x` and `overscroll-behavior-y` instead.
- `overscroll-behavior-inline` sets the x axis and `overscroll-behavior-block` the y axis.
