# matchMedia

> Evaluates a media query and reports changes to its result.

Source: https://skathi.land/web-platform/match-media/

- Kind: Method (DOM and events)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- MDN: https://developer.mozilla.org/docs/Web/API/Window/matchMedia

## Syntax

```ts
matchMedia(query: string): MediaQueryList
```

## Examples

### Follow the system's dark mode in a canvas

```ts
const dark = matchMedia("(prefers-color-scheme: dark)");

export function watchScheme(redraw: (dark: boolean) => void) {
  redraw(dark.matches);
  dark.addEventListener("change", (e) => redraw((e as MediaQueryListEvent).matches));
}
```

### Skip a decorative animation for reduced motion

```ts
export function celebrate(badge: HTMLElement) {
  if (matchMedia("(prefers-reduced-motion: reduce)").matches) return;
  badge.animate([{ transform: "scale(1)" }, { transform: "scale(1.2)" }, { transform: "scale(1)" }], 300);
}
```

## Edge cases

- A query that does not parse matches `false` and logs an advisory once per query.
- `onchange` runs before the listeners added with `addEventListener`.

## Types

### MediaQueryListEvent

```ts
interface MediaQueryListEvent extends Event {
    readonly matches: boolean;
    readonly media: string;
}
```
