# %

> A percentage of a reference value, usually a size of the containing block.

Source: https://skathi.land/css/unit-percent/

- Kind: Unit (Values and units)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Values/percentage

## Examples

### Split two panes by percentage

```css
.workspace {
  display: flex;
  height: 100%;
}
.file-tree {
  width: 28%;
}
.editor {
  width: 72%;
}
```

### Center a popover under its anchor

`left` takes a percentage of the containing block; `translateX()` takes one of the popover's own width.

```css
.popover {
  position: absolute;
  top: 100%;
  left: 50%;
  transform: translateX(-50%);
}
```

## Edge cases

- A `font-size` percentage is of the parent's font size, and so is a percentage inside a `font-size` `calc()`, such as `calc(50% + 2px)`.
- A `line-height` percentage resolves against the element's own font size, and children inherit the resulting px, not the percentage.
- In an `@media` width or height test, a percentage drops the whole block with an advisory.
