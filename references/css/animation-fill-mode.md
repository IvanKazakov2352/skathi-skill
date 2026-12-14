# animation-fill-mode

> Sets which styles an animation applies before it starts and after it ends.

Source: https://skathi.land/css/animation-fill-mode/

- Kind: Property (Transitions and animations)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Properties/animation-fill-mode

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `none` | Supported | 0.2.0 |  |
| `both` | Supported | 0.2.0 |  |

## Examples

### Keep a toast where its entrance ends

`both` shows the `from` keyframe during the 100 ms delay and keeps the `to` keyframe after the end, over the toast's own `opacity: 0`.

```css
@keyframes toast-in {
  from {
    transform: translateY(16px);
    opacity: 0;
  }
  to {
    transform: translateY(0px);
    opacity: 1;
  }
}
.toast {
  opacity: 0;
  animation: toast-in 250ms ease-out 100ms both;
}
```

## Edge cases

- `forwards` holds, for each property, the last keyframe that sets it; a property with no `100%` keyframe ends on the element's own value.
- A lone `animation-fill-mode` in another rule or an inline style changes the animation already declared instead of replacing the list.

## Related

- [animation](animation.md)
