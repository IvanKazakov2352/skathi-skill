# @starting-style

> Defines the starting values a transition runs from when an element is first rendered.

Source: https://skathi.land/css/at-starting-style/

- Kind: At-rule (At-rules)
- Status in Skathi: Partial since 0.7.0
- Platforms: Windows: partial, macOS: partial, Linux: partial
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/At-rules/@starting-style

## Behavior

- Use a top-level block of style rules or nest a block of declarations directly in a style rule.
- Starting declarations enter the ordinary cascade and inherit from the parent’s after-change style. They apply when a box is inserted or revealed from `display: none`.

## Examples

### Fade a panel in when it is shown

```css
.panel {
  display: block;
  opacity: 1;
  translate: 0;
  transition: opacity 220ms ease, translate 220ms ease, display 220ms allow-discrete;

  @starting-style {
    opacity: 0;
    translate: 0 8px;
  }
}
.panel[hidden] {
  display: none;
  opacity: 0;
  translate: 0 8px;
}
```

## Limitations

- Cascade layers and nested relative selectors follow the engine’s existing CSS nesting limitations.

## Related

- [transition](transition.md)
- [transition-behavior](transition-behavior.md)
- [display](display.md)
- [translate](translate.md)
