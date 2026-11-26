# @supports

> Applies styles only when the engine supports the declarations or selectors tested.

Source: https://skathi.land/css/at-supports/

- Kind: At-rule (At-rules)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/At-rules/@supports

## Behavior

- Uses the same declaration and selector checks as `CSS.supports()`. Some accepted values leave the native layout unchanged.

## Examples

### Fall back to an opaque sheet without background blur

```css
.sheet {
  background-color: rgb(28 30 34 / 0.96);
}
@supports (backdrop-filter: blur(12px)) {
  .sheet {
    background-color: rgb(28 30 34 / 0.7);
    backdrop-filter: blur(12px);
  }
}
```

### Choose a layout path from script

```ts
const fitsContent = CSS.supports("width", "fit-content");
const canBlur = CSS.supports("(backdrop-filter: blur(8px)) and (display: grid)");
document.documentElement.classList.toggle("no-fit-content", !fitsContent);
document.documentElement.classList.toggle("no-blur", !canBlur);
```

## Edge cases

- `(width: fit-content)` is false. `(resize: none)` and `(tab-size: 4)` are true, even though boxes have no resize handle and tab sizing is fixed.
- `(-webkit-backdrop-filter: blur(2px)) or (backdrop-filter: blur(2px))` is true when either spelling applies.
- `selector()` tests what the cascade can run: `selector(:has(a))` is true, while `selector(::first-line)` and `selector(:not(:hover))` are false.
- `CSS.supports()` gives the same answers, in its one-argument and two-argument forms.
