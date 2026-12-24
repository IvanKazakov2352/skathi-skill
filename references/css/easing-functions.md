# Easing functions

> Curves that set how an animated value progresses over time.

Source: https://skathi.land/css/easing-functions/

- Kind: Feature (Transitions and animations)
- Status in Skathi: Partial since 0.2.0
- Platforms: Windows: partial, macOS: partial, Linux: partial
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Values/easing-function

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `keywords (ease, linear, ease-in, …)` | Supported | 0.2.0 |  |
| `cubic-bezier()` | Supported | 0.2.0 |  |
| `steps()` | Supported | 0.2.0 |  |
| `spring()` | Supported | 0.15.0 | A damped spring that keeps its speed when it is interrupted; see `spring()`. |
| `linear(…)` | Not planned | 0.2.0 |  |

## Examples

### Blink a text caret

`step-end` holds each keyframe until the next one, so the caret switches instead of fading.

```css
@keyframes blink {
  50% {
    opacity: 0;
  }
}
.caret {
  width: 1px;
  height: 16px;
  background-color: #202124;
  animation: blink 1s step-end infinite;
}
```

### Open a bottom sheet on a CSS curve from script

```ts
const sheet = document.querySelector<HTMLElement>(".bottom-sheet")!;

sheet.animate([{ transform: "translateY(100%)" }, { transform: "translateY(0px)" }], {
  duration: 280,
  easing: "cubic-bezier(0.2, 0, 0, 1)",
});
```

## Edge cases

- `step-start` is `steps(1, jump-start)` and `step-end` is `steps(1, jump-end)`.
- `steps(1, jump-none)` is invalid CSS; Skathi runs it as `steps(2, jump-none)` and gives an advisory.
- `CSS.supports("animation-timing-function", "linear(0, 1)")` returns `false`, and `element.animate()` throws a `TypeError` for a `linear()` easing. Test for it before you use one.

## Related

- [spring()](function-spring.md)
- [transition-timing-function](transition-timing-function.md)
- [animation-timing-function](animation-timing-function.md)
