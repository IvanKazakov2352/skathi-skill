# ::slotted()

> Selects elements placed into a slot of a shadow DOM.

Source: https://skathi.land/css/pseudo-slotted/

- Kind: Pseudo-element (Selectors)
- Status in Skathi: Not planned
- Platforms: Windows: not planned, macOS: not planned, Linux: not planned
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Selectors/::slotted

## Behavior

- Vue's `:slotted()` in `<style scoped>` is a different feature and works.

## Edge cases

- No advisory is printed, and the other selectors of its list still apply.

## Limitations

- There is no shadow DOM, so it matches nothing.

## Related

- [Scoped styles (`<style scoped>`)](feature-scoped-styles.md)
