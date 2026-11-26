# CSS modules (`<style module>`)

> Exposes a Vue component's class names as locally scoped, generated names through `$style` or `useCssModule()`.

Source: https://skathi.land/css/feature-css-modules/

- Kind: Feature (Stylesheets)
- Status in Skathi: Planned
- Platforms: Windows: planned, macOS: planned, Linux: planned

## Edge cases

- `sk dev` and `sk build` print an advisory for each `<style module>` block. Its rules are still compiled, with the class names as written, unhashed.
- `useCssModule()` prints an advisory and returns `{}`, so every class lookup is `undefined`.

## Limitations

- `useCssModule()` returns `{}`.
