# Menus and tooltips with CSS anchors

> Place a menu, a tooltip or a highlight against another element with CSS alone, and keep it there while the page scrolls and resizes.

Source: https://skathi.land/guides/anchor-positioning/

New in 0.15


CSS anchor positioning places an out-of-flow box against another element, its anchor. The box follows the anchor through scrolling, resizing and layout changes in the same frame, with no script and no `getBoundingClientRect()`. It works for boxes inside the window. A menu that must reach past the window's edge needs its own window: use [`SkContextMenu`](../elements/sk-context-menu.md).

It takes three steps: name the anchor with [`anchor-name`](../css/anchor-name.md), take the box out of the flow with `position: absolute` or `fixed`, and point it at the name with [`position-anchor`](../css/position-anchor.md).

## A menu under its button

<Demo
  id="css-guides/menu"
  caption="The menu opens below its button, or above it near the window's edge, and stays with it while the list scrolls."
  label="A list of files with a menu button in each row: the menu of a row near the top opens downwards, the menu of a row near the bottom opens upwards, and it follows its row while the list scrolls and changes sides at the window's edge"
  width={1280}
  height={842}
/>

```vue title="SortMenu.vue"
<script setup lang="ts">
import { ref } from "vue";

const orders = ["Name", "Date changed", "Size"];
const order = ref(orders[0]);
const open = ref(false);

function choose(name: string) {
  order.value = name;
  open.value = false;
}
</script>

<template>
  <div class="sort">
    <button class="trigger" @click="open = !open">Sort: {{ order }}</button>
    <div v-if="open" class="menu" role="menu">
      <button v-for="name in orders" :key="name" role="menuitem" @click="choose(name)">{{ name }}</button>
    </div>
  </div>
</template>

<style scoped>
.sort {
  anchor-scope: --trigger;
}
.trigger {
  anchor-name: --trigger;
}
.menu {
  position: fixed;
  position-anchor: --trigger;
  position-area: bottom span-right;
  position-try-fallbacks:
    flip-block,
    flip-inline,
    flip-block flip-inline;
  min-width: anchor-size(width);
}
.menu {
  display: flex;
  flex-direction: column;
  padding: 4px;
  border-radius: 8px;
  background: #2a2a2e;
}
</style>
```

```svelte title="SortMenu.svelte"
<script lang="ts">
  const orders = ["Name", "Date changed", "Size"];
  let order = $state(orders[0]);
  let open = $state(false);

  function choose(name: string) {
    order = name;
    open = false;
  }
</script>

<div class="sort">
  <button class="trigger" onclick={() => (open = !open)}>Sort: {order}</button>
  {#if open}
    <div class="menu" role="menu">
      {#each orders as name (name)}
        <button role="menuitem" onclick={() => choose(name)}>{name}</button>
      {/each}
    </div>
  {/if}
</div>

<style>
  .sort {
    anchor-scope: --trigger;
  }
  .trigger {
    anchor-name: --trigger;
  }
  .menu {
    position: fixed;
    position-anchor: --trigger;
    position-area: bottom span-right;
    position-try-fallbacks:
      flip-block,
      flip-inline,
      flip-block flip-inline;
    min-width: anchor-size(width);
  }
  .menu {
    display: flex;
    flex-direction: column;
    padding: 4px;
    border-radius: 8px;
    background: #2a2a2e;
  }
</style>
```

- [`position-area`](../css/position-area.md) cuts the window into nine cells around the button. `bottom span-right` is the row under it, from its left edge to the window's right edge, and the menu sits at the edge nearest the button.
- [`anchor-size(width)`](../css/function-anchor-size.md) makes the menu at least as wide as the button.
- [`position-try-fallbacks`](../css/position-try-fallbacks.md) opens the menu upwards when there is no room below, to the left when there is none on the right, or both.
- `position: fixed` takes the menu out of every scroll container and clip around the button.
- [`anchor-scope`](../css/anchor-scope.md) keeps the name inside the component. Without it, two of these menus on a page would both use the last button.

## One tooltip for a toolbar

A name can move. Here the hovered button takes it, and one tooltip serves every button:

<Demo
  id="css-guides/tooltip"
  caption="One tooltip for every button. It slides along at the window's side and turns upwards at the bottom."
  label="The pointer goes along a toolbar and a status bar: one tooltip appears centred under each toolbar button, moves inwards near the window's side and sits above the status bar's items"
  width={1280}
  height={842}
/>

```vue title="ToolbarTooltip.vue"
<script setup lang="ts">
import { ref } from "vue";

const tools = [
  { icon: "↶", label: "Undo" },
  { icon: "↷", label: "Redo" },
  { icon: "⌕", label: "Find in this document" },
];
const label = ref("");
</script>

<template>
  <div class="toolbar">
    <button
      v-for="tool in tools"
      :key="tool.label"
      :aria-label="tool.label"
      @mouseenter="label = tool.label"
      @mouseleave="label = ''"
    >
      {{ tool.icon }}
    </button>
  </div>
  <div v-if="label" class="tooltip" role="tooltip">{{ label }}</div>
</template>

<style scoped>
.toolbar button:hover {
  anchor-name: --hovered;
}
.tooltip {
  position: fixed;
  position-anchor: --hovered;
  position-area: bottom;
  position-try-fallbacks: flip-block;
  margin-top: 6px;
  pointer-events: none;
}
.toolbar {
  display: flex;
  gap: 4px;
}
.tooltip {
  padding: 4px 8px;
  border-radius: 6px;
  background: #2a2a2e;
}
</style>
```

```svelte title="ToolbarTooltip.svelte"
<script lang="ts">
  const tools = [
    { icon: "↶", label: "Undo" },
    { icon: "↷", label: "Redo" },
    { icon: "⌕", label: "Find in this document" },
  ];
  let label = $state("");
</script>

<div class="toolbar">
  {#each tools as tool (tool.label)}
    <button aria-label={tool.label} onmouseenter={() => (label = tool.label)} onmouseleave={() => (label = "")}>
      {tool.icon}
    </button>
  {/each}
</div>
{#if label}
  <div class="tooltip" role="tooltip">{label}</div>
{/if}

<style>
  .toolbar button:hover {
    anchor-name: --hovered;
  }
  .tooltip {
    position: fixed;
    position-anchor: --hovered;
    position-area: bottom;
    position-try-fallbacks: flip-block;
    margin-top: 6px;
    pointer-events: none;
  }
  .toolbar {
    display: flex;
    gap: 4px;
  }
  .tooltip {
    padding: 4px 8px;
    border-radius: 6px;
    background: #2a2a2e;
  }
</style>
```

`position-area: bottom` centers the tooltip under its button. Near the window's side it slides along until it fits, and at the bottom `flip-block` puts it above. The margin turns with it.

A `::before` or `::after` needs no name: the element it belongs to is its anchor.

```css
.badge-host::after {
  content: "3";
  position: absolute;
  position-area: top right;
}
```

## When there is no room

A box keeps its position until it no longer fits. It then takes the first of its `position-try-fallbacks` that does, and keeps that one in turn, so it does not jump while the page scrolls around an edge.

An entry is a flip, another `position-area`, or the name of a [`@position-try`](../css/at-position-try.md) rule that sets the insets, margins, sizes and alignment:

```css
.panel {
  position: fixed;
  position-anchor: --trigger;
  position-area: right span-bottom;
  width: 320px;
  position-try-fallbacks: flip-inline, --below;
}
@position-try --below {
  position-area: bottom;
  width: 100%;
}
```

A long list is better on the side with more room, scrolling if it has to. [`position-try-order`](../css/position-try-order.md) sorts the positions by the room they have, and `max-height: 100%` is the height of the area:

```css
.listbox {
  position: fixed;
  position-anchor: --field;
  position-area: bottom;
  position-try: most-height flip-block;
  max-height: 100%;
  overflow-y: auto;
}
```

A box disappears while its anchor is scrolled out of view, so a menu does not float over a row that is gone. [`position-visibility: always`](../css/position-visibility.md) keeps it.

## Line up single edges

<Demo
  id="css-guides/tabs"
  caption="The underline takes the place and the width of the selected tab."
  label="Four tabs of different widths: with each click the underline slides to the selected tab and takes its width"
  width={1280}
  height={842}
/>

Use [`anchor()`](../css/function-anchor.md) in `top`, `right`, `bottom`, `left` and `inset` to line up one edge at a time, alone or in `calc()`. This underline slides between tabs, because a transition also runs when the anchor changes:

```css
.tab[aria-selected="true"] {
  anchor-name: --selected;
}
.underline {
  position: absolute;
  top: anchor(--selected bottom);
  left: anchor(--selected left);
  width: anchor-size(--selected width);
  height: 2px;
  transition:
    left 160ms ease,
    width 160ms ease;
}
```

The second argument is a fallback for when there is no anchor: `left: anchor(--selected left, 0px)`.

## Which element an anchor name finds

- An anchor in the flow can be anywhere in the document. One that is `absolute` or `fixed`, or inside such an element, must come before the box.
- The anchor cannot be the box's own containing block, the nearest ancestor with a `position` for an `absolute` box. Remove `position: relative` from the button, or use `position: fixed`.
- When several elements have the name, the box takes its nearest ancestor with it, or else the last one in the document.
- An element with `display: none` is no anchor. The box is then placed by its other properties.
- Only the default anchor, the one in `position-anchor`, carries the box along when it scrolls. A box that reads another element by name in `anchor()` stays where that element was when the box appeared.
