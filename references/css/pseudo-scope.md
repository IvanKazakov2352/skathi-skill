# :scope

> Matches the element a selector is scoped to, such as the element `querySelector()` is called on.

Source: https://skathi.land/css/pseudo-scope/

- Kind: Pseudo-class (Selectors)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Selectors/:scope

## Behavior

- Supported in `querySelector()`.

## Examples

### Query the direct children of a list

```ts
const playlist = document.querySelector(".playlist")!;
const tracks = playlist.querySelectorAll(":scope > .track");
const current = playlist.querySelector(":scope > .track.playing");
current?.scrollIntoView();
```

## Edge cases

- In a stylesheet, `:scope` matches the root element, as `:root` does.
