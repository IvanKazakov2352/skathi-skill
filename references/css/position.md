# position

> Sets how an element is positioned: in the flow, offset, or taken out of the flow.

Source: https://skathi.land/css/position/

- Kind: Property (Layout)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Properties/position

## Behavior

- A `fixed` box is not clipped by the `overflow` of its ancestors. As in browsers, an ancestor with a `transform`, `filter`, `backdrop-filter`, `will-change: transform` or `contain: layout` or `paint` contains the box instead of the window: the box is placed in that ancestor, scrolls with it and is clipped by it.
- A `sticky` box's offset is applied when the frame is painted, from that frame's scroll position: no scroll listener or re-render is involved.
- `getBoundingClientRect()`, `offsetTop`, `elementFromPoint()` and `IntersectionObserver` see a stuck box where it is painted.
- As in browsers, an ancestor with `overflow: hidden` is a scroll container, so a `sticky` box inside it sticks to that ancestor. Use `overflow: clip` to clip without becoming the reference.

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `static` | Supported | 0.2.0 | `top`, `right`, `bottom` and `left` do not move the box. |
| `relative` | Supported | 0.2.0 | With `z-index: auto` or `0`, the box paints above in-flow siblings. |
| `absolute` | Supported | 0.2.0 |  |
| `fixed` | Supported | 0.2.0 | Placed against the window, and stays there whatever scrolls around it. |
| `sticky` | Supported | 0.3.0 | Held at `top`, `right`, `bottom` and `left` from the nearest scroll container's edges, without leaving its parent. |

## Examples

### Pin an unread badge to an avatar's corner

```css
.avatar {
  position: relative;
  width: 40px;
  height: 40px;
}
.avatar .badge {
  position: absolute;
  top: -4px;
  right: -4px;
}
```

### Show a toast over the whole window

A `fixed` box is placed against the window from anywhere in the page. The `<Teleport>` keeps it there even when an ancestor has a `transform` or a `filter`, which would contain it.

```vue
<script setup lang="ts">
defineProps<{ message: string }>();
</script>

<template>
  <Teleport to="body">
    <div class="toast">{{ message }}</div>
  </Teleport>
</template>

<style scoped>
.toast {
  position: fixed;
  right: 16px;
  bottom: 16px;
  z-index: 100;
}
</style>
```

### Keep each section's header on top while its section scrolls

The header stays inside its `<section>`, so the next section's header pushes it out.

```vue
<template>
  <div class="list">
    <section v-for="group in groups" :key="group.name">
      <h3 class="header">{{ group.name }}</h3>
      <div v-for="item in group.items" :key="item.id" class="row">{{ item.label }}</div>
    </section>
  </div>
</template>

<style scoped>
.list {
  height: 400px;
  overflow: auto;
}
.header {
  position: sticky;
  top: 0;
  background: white;
}
</style>
```

### Freeze the header row and the first column of a grid

The corner cell is sticky on both axes. The `z-index` values keep the header over the column and the corner over both.

```css
.sheet {
  overflow: auto;
}
.sheet .row {
  display: flex;
}
.sheet .head {
  position: sticky;
  top: 0;
  z-index: 2;
}
.sheet .row > :first-child {
  position: sticky;
  left: 0;
  z-index: 1;
}
.sheet .head > :first-child {
  z-index: 3;
}
```

## Edge cases

- A `fixed` box whose parent is not the size of the window prints an advisory in `sk dev`.
- In a pop-out window, a `fixed` box is placed against the pop-out's edges, not the main window's, with a one-time advisory.
- `fixed` and `sticky` always open a stacking context, even with `z-index: auto`.
- `position: relative` paints above overlapping in-flow siblings at `z-index: auto` or `0`. A zero z-index also contains the z-indices of its descendants.
- A `sticky` box with `z-index: auto` paints over the in-flow content after it, as in a browser.
- The nearest ancestor with `overflow` `hidden`, `scroll` or `auto` is the scroll container a `sticky` box holds to. Inside an `overflow: hidden` card it holds to the card, and so does not follow the page's scroll.
- A percentage or `calc()` in `top` or `bottom` resolves against the scroll container's height, and in `left` or `right` against its width.
- With no inset set, a `sticky` box stays where the flow put it.
- When `top` and `bottom` both apply and conflict, `top` wins; likewise `left` over `right`.

## Limitations

- The app's root element stands for the window: a `transform` or `filter` on it does not contain `fixed` boxes. Nor does a `transform` that only a running animation or transition sets.
- Under an ancestor with a `transform` that sits between a `sticky` box and its scroll container, the box is held against the untransformed edges.

## Related

- [top](top.md)
- [right](right.md)
- [bottom](bottom.md)
- [left](left.md)
- [inset](inset.md)
- [z-index](z-index.md)
