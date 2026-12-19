# @container

> Applies styles based on the size of an ancestor query container.

Source: https://skathi.land/css/at-container/

- Kind: At-rule (At-rules)
- Status in Skathi: Supported since 0.4.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/At-rules/@container

## Behavior

- Size queries accept `width`, `height`, `inline-size`, `block-size`, `aspect-ratio` and `orientation`. Combine conditions with `and`, `or` and `not`. Lengths and ratios also support range comparisons. Lengths can use CSS pixels, physical units, `rem` or the container's `em`. The `lh` unit uses the query container’s computed line height and `rlh` uses the root’s. Use `container-type: size` to query an ancestor's ratio or orientation.
- An optional name picks the nearest ancestor with that `container-name`; otherwise the nearest container that can answer every feature in the query.
- Style queries on custom properties: `style(--theme: dark)` and `style(--dense)`.
- Nests inside `@media`, `@supports` and another `@container`, and holds `@media` blocks.
- The query sees the container's content box as the frame lays it out, including while a transition or animation resizes it; `getBoundingClientRect()` and `ResizeObserver` see the restyled layout.

## Examples

### Arrange the caption controls in a row on a wide preview

The query measures the preview's content box. It also works in a portrait window.

```css
.preview {
  container-type: size;
  width: 300px;
  height: 200px;
}
.caption { display: flex; flex-direction: column; }
@container (aspect-ratio >= 3/2) {
  .caption { flex-direction: row; }
}
```

### Nested named containers

Each rule asks its own container: the toolbar's spacing follows the page, its labels the panel it sits in.

```css
.page {
  container: page / inline-size;
}
.panel {
  container: panel / inline-size;
}
@container page (width >= 60rem) {
  .toolbar {
    gap: 12px;
  }
}
@container panel (width < 320px) {
  .toolbar .label {
    display: none;
  }
}
```

### Switch on a theme the container sets

```css
.sidebar {
  --tone: muted;
}
@container style(--tone: muted) {
  .item {
    opacity: 0.7;
  }
}
```

## Edge cases

- With no container that can answer the query (no ancestor of that name, or only `inline-size` ones for a `height` query), the rules do not apply, and neither does their `not`.
- Before the container's first layout its size is unknown; the frame lays it out, restyles and lays out again before painting, so the first paint already answers the query.
- An element mounted in that frame starts no transition from the unknown-size style.
- A container whose size depends on its own query results (a cycle) stops after 8 layouts in one frame, with an advisory.

## Limitations

- A query that uses an unsupported feature (scroll-state queries, style queries on standard properties, `%` or viewport units) drops its whole block, with an advisory.
- A query container in a pop-out window settles a frame late after that window's own layout moves it.

## Related

- [container-type](container-type.md)
- [container-name](container-name.md)
- [container](container.md)
- [Container query units](unit-container.md)
- [aspect-ratio](aspect-ratio.md)
- [@media (aspect-ratio)](media-aspect-ratio.md)
