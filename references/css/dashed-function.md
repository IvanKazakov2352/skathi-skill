# <dashed-function>

> A call of a custom function defined with `@function`, such as `--pad(8px)`.

Source: https://skathi.land/css/dashed-function/

- Kind: Feature (Values and units)
- Status in Skathi: Supported since 0.4.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Experimental on the web.
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Values/dashed-function

## Behavior

- Works anywhere a value goes, including inside `var()` fallbacks, `calc()`, other functions, custom properties, `@keyframes` and `element.animate()`.
- Arguments may hold `var()` and other calls. An argument with a comma in it is wrapped in braces: `--first({a, b})`.

## Related

- [@function](at-function.md)
- [var()](function-var.md)
