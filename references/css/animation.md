# animation

> Runs `@keyframes` animations on an element, setting every animation property in one declaration.

Source: https://skathi.land/css/animation/

- Kind: Shorthand (Transitions and animations)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Properties/animation

## Behavior

- Per-property keyframe timelines, every fill mode, direction and play state are supported.

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `spin 1s linear infinite` | Supported | 0.2.0 |  |
| `none` | Supported | 0.2.0 |  |

## Examples

### Spin a loading indicator

```css
@keyframes spin {
  to {
    transform: rotate(360deg);
  }
}
.spinner {
  width: 20px;
  height: 20px;
  border-radius: 10px;
  border: 2px solid #dadce0;
  border-top-color: #1a73e8;
  animation: spin 800ms linear infinite;
}
```

### Fade a panel in while it rises

Each animation in the list runs on its own clock, so the fade ends before the movement does.

```css
@keyframes fade-in {
  from {
    opacity: 0;
  }
}
@keyframes rise {
  from {
    transform: translateY(8px);
  }
}
.panel {
  animation: fade-in 200ms ease-out, rise 300ms ease-out;
}
```

## Edge cases

- When the OS asks for reduced motion, CSS animations do not start and fire no events. Turning the setting on cancels running ones with `animationcancel`.
- `display: none` on the element or an ancestor cancels its animations with `animationcancel`; showing it again starts them from the beginning.
- An animation with a `0s` duration and no delay never runs: neither `animationstart` nor `animationend` fires.
- Skathi fires `animationstart`, `animationend` and `animationcancel`, and they bubble; `animationiteration` is not fired.
- Once `animationend` has fired, removing the animation fires no `animationcancel`.

## Related

- [animation-name](animation-name.md)
- [animation-duration](animation-duration.md)
- [animation-timing-function](animation-timing-function.md)
- [animation-delay](animation-delay.md)
- [animation-iteration-count](animation-iteration-count.md)
- [animation-direction](animation-direction.md)
- [animation-fill-mode](animation-fill-mode.md)
- [animation-play-state](animation-play-state.md)
- [@keyframes](at-keyframes.md)
