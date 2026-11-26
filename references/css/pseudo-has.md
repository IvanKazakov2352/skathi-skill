# :has()

> Matches elements that have a descendant or sibling matching the selector given.

Source: https://skathi.land/css/pseudo-has/

- Kind: Pseudo-class (Selectors)
- Status in Skathi: Partial since 0.2.0
- Platforms: Windows: partial, macOS: partial, Linux: partial
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Selectors/:has

## Behavior

- Descendant, `>`, `+` and `~` relations are supported.

## Examples

### Drop the padding of cards whose first level holds an image

```css
.card:has(> img) {
  padding: 0;
}
```

### Grey out a field label when its input is disabled

```css
.field:has(input:disabled) .field-label {
  color: #7d838c;
}
```

### Block the workspace while a modal is open

```css
body:has(.modal[data-open]) .workspace {
  pointer-events: none;
  opacity: 0.6;
}
```

## Edge cases

- `:has(> x)` looks at children only and `:has(+ x)` at the next sibling only; `:has(x)` searches every descendant.
- It looks through Vue fragments, so elements rendered under a `v-if` or `v-for` count.

## Limitations

- `:has()` cannot be nested.
- A user-action state inside `:has()` is not supported.
- It does not work in `querySelector()`, `querySelectorAll()`, `matches()` or `closest()`: the query matches nothing and prints an advisory. Filter the results in script instead.
