# Cascade: `!important`, specificity, source order

> The rules that decide which declaration wins when several apply to the same element.

Source: https://skathi.land/css/feature-cascade/

- Kind: Feature (Stylesheets)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported

## Examples

### Let a selected row's colors win over hover

`.row.selected` and `.row:hover` have equal specificity, so source order decides: the later rule wins while the selected row is hovered.

```css
.row {
  background: transparent;
}
.row:hover {
  background: #ffffff10;
}
.row.selected {
  background: #4f8cff33;
}
```

### Force a disabled look over component styles

```css
.toolbar-button {
  opacity: 1;
  pointer-events: auto;
}
[aria-disabled="true"] {
  opacity: 0.4 !important;
  pointer-events: none !important;
}
```

## Edge cases

- Inline declarations beat every rule's normal declarations, `:hover` rules included; a rule's `!important` beats inline normal declarations; inline `!important` beats both.
- A base rule of higher specificity still beats a `:hover`, `:focus` or `:active` rule while that state is live, as in a browser.
- The `hidden` attribute is styled by `:where([hidden]) { display: none }`, which has zero specificity, so any author `display` on the element shows it again.
