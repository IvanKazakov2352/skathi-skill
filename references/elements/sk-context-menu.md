# SkContextMenu

> The components that open a context menu or dropdown in native popups that can extend past the window's edge, with submenus and full keyboard navigation. What they render, their props and events, and where the full guide is.

Source: https://skathi.land/elements/sk-context-menu/


A right-click menu on a file, the "…" button on a row, a dropdown under a toolbar button, a submenu that opens past the window's edge: each is an `SkContextMenu`. Its items are your own components, so a menu row can hold an icon, a shortcut hint or a checkbox.

<Demo
  id="elements/sk-context-menu"
  caption="A context menu opened on a row and driven by the keyboard into its submenu, then the same menu as a dropdown under the row's … button."
/>

`SkContextMenu`, `SkMenuItem`, `SkMenuSeparator` and `SkSubmenu` are components, not custom elements. Each level of the menu is painted in an owned native popup that keeps the opening window active, so a menu is never clipped by the window that opened it.

[Menus past the window's edge](../guides/pop-out-windows.md#menus-past-the-windows-edge) is the full guide: anchors, aim towards submenus, keyboard handling for custom rows, the debug overlay and the platform notes. This page is the summary.

## Open a menu on a row

One menu serves every row. Call `open(anchor, context)` on its ref: pass the `contextmenu` event to open at the pointer, or an element to open under it as a dropdown. The slot receives the latest `context`.

```vue title="ContextMenu.vue"
<script setup lang="ts">
import { ref, useTemplateRef } from "vue";
import {
  SkContextMenu,
  SkMenuItem,
  SkMenuSeparator,
  SkSubmenu,
  type SkContextMenuHandle,
} from "@skathi-native/runtime";

const menu = useTemplateRef<SkContextMenuHandle<string>>("menu");
const files = ["Notes.txt", "Draft.txt"];
const last = ref("");
</script>

<template>
  <main class="files">
    <button
      v-for="file in files"
      :key="file"
      @contextmenu.prevent="menu?.open($event, file)"
      @click="menu?.open($event.currentTarget as Element, file)"
    >
      {{ file }}
    </button>
    <output>{{ last }}</output>
  </main>
  <SkContextMenu ref="menu" v-slot="{ context: file }" aria-label="File actions" backdrop="acrylic">
    <SkMenuItem @select="last = 'Opened ' + file">Open</SkMenuItem>
    <SkMenuItem disabled>Rename</SkMenuItem>
    <SkMenuSeparator />
    <SkSubmenu label="Copy">
      <SkMenuItem @select="last = 'Copied ' + file">File name</SkMenuItem>
    </SkSubmenu>
  </SkContextMenu>
</template>

<style>
.files {
  display: flex;
  flex-direction: column;
  align-items: flex-start;
  gap: 8px;
  padding: 16px;
}
</style>
```

```svelte title="ContextMenu.svelte"
<script lang="ts">
  import {
    SkContextMenu,
    SkMenuItem,
    SkMenuSeparator,
    SkSubmenu,
    type SkContextMenuHandle,
  } from "@skathi-native/runtime/svelte";
  let menu: SkContextMenuHandle<string> | undefined = $state();
  const files = ["Notes.txt", "Draft.txt"];
  let last = $state("");
</script>

<main class="files">
  {#each files as file (file)}
    <button oncontextmenu={(e) => menu?.open(e, file)} onclick={(e) => menu?.open(e.currentTarget, file)}>{file}</button
    >
  {/each}
  <output>{last}</output>
</main>
<SkContextMenu bind:this={menu} aria-label="File actions" backdrop="acrylic">
  {#snippet children({ context: file })}
    <SkMenuItem onselect={() => (last = "Opened " + file)}>Open</SkMenuItem>
    <SkMenuItem disabled>Rename</SkMenuItem>
    <SkMenuSeparator />
    <SkSubmenu label="Copy">
      <SkMenuItem onselect={() => (last = "Copied " + file)}>File name</SkMenuItem>
    </SkSubmenu>
  {/snippet}
</SkContextMenu>

<style>
  .files {
    display: flex;
    flex-direction: column;
    align-items: flex-start;
    gap: 8px;
    padding: 16px;
  }
</style>
```

The Menu key and Shift+F10 open a menu from the `contextmenu` event too, anchored to the focused element. To open at a saved point, pass `{ x, y }` in the main window's client CSS pixels, or `{ x, y, owner: element }` for the window that contains `element`.

## What it renders

While open, `SkContextMenu` renders a `div.sk-context-menu` with `role="menu"`; while closed it renders nothing. Attributes you put on it, such as `aria-label` or a class, land on that `div`.

| Component         | Renders                                                                                        |
| ----------------- | ---------------------------------------------------------------------------------------------- |
| `SkMenuItem`      | `div.sk-menu-item`, `role="menuitem"`, with your content                                       |
| `SkMenuSeparator` | `div.sk-menu-separator`, `role="separator"`                                                    |
| `SkSubmenu`       | a `div.sk-menu-item` trigger with the label and a `span.sk-menu-arrow`, and its own popup menu |

Style the menu through these classes. Rows with `role="menuitemcheckbox"` or `role="menuitemradio"`, and rows marked `data-sk-menu-row`, take part in arrow-key navigation too.

## Props, events and exposed values

| Component         | Props                                                                                                     | Events                                |
| ----------------- | --------------------------------------------------------------------------------------------------------- | ------------------------------------- |
| `SkContextMenu`   | `backdrop`, `corner`, `shadow`, `placement` (`"below"` or `"above"` an element anchor), `aim`, `debugAim` | `close(reason)` (`onclose`)           |
| `SkMenuItem`      | `disabled`                                                                                                | `select` (`onselect`), with the click |
| `SkSubmenu`       | `label` (required), `disabled`, `backdrop`, `corner`, `shadow`                                            | `close(reason)` (`onclose`)           |
| `SkMenuSeparator` |                                                                                                           |                                       |

`backdrop` is `"acrylic"` (the default), `"mica"`, `"mica-alt"`, `"transparent"` or `"none"`; `corner` is `"system"`, `"none"`, `"small"` or `"round"` (the default). They apply live, and a submenu inherits each one it does not set.

`aim` decides whether a row crossed on the way to an open submenu takes over: `"wedge"` (the default), `"motion"` or `"none"`, as described in [Menus past the window's edge](../guides/pop-out-windows.md#menus-past-the-windows-edge). It is read when a menu opens, and submenus inherit it.

The ref exposes `open(anchor, context?)` and `close()`. Selecting an enabled item runs its `select` handler and closes the whole menu; Escape at the top level, a press outside it, or `close()` dismisses it.

`close` in Vue and `onclose` in Svelte receive the exported `SkMenuCloseReason`:

| Reason     | Cause                                                                      |
| ---------- | -------------------------------------------------------------------------- |
| `select`   | An enabled item was selected                                               |
| `escape`   | Escape, or Left from a submenu                                             |
| `tab`      | Tab dismissed the whole menu                                               |
| `outside`  | A press outside, or a native dismissal whose cause cannot be distinguished |
| `blur`     | The owner deactivated or minimized                                         |
| `close`    | `close()`, unmount, or owner teardown                                      |
| `reopen`   | Another `open()` replaced the top-level menu                               |
| `replaced` | A sibling row replaced the submenu                                         |
| `parent`   | A level above this submenu closed                                          |

Each removed level emits once, innermost first. The initiating level receives the cause; its descendants receive `parent`. Existing handlers that ignore the argument continue to work.

## Keyboard

| Key                                     | What it does                                    |
| --------------------------------------- | ----------------------------------------------- |
| Up, Down                                | move between enabled rows, wrapping at the ends |
| Home, End                               | move to the first or last enabled row           |
| Right                                   | open the active row's submenu                   |
| Left                                    | close a submenu and return to its parent        |
| Left, Right on a row with a range input | step the range input                            |
| Enter, Space                            | select the active row, or open its submenu      |
| Escape                                  | close the innermost menu                        |
| Tab                                     | close the whole menu                            |
| Menu key, Shift+F10                     | open from `contextmenu`, at the focused element |

The owner window keeps the keyboard focus and receives the keys the menu leaves unhandled.

## See also

- [Menus past the window's edge](../guides/pop-out-windows.md#menus-past-the-windows-edge): the guide.
- [`SkKbd`](sk-kbd.md): a shortcut hint for a menu row, with `variant="plain"`.
- [`SkWindow`](sk-window.md): a pop-out window of your own, for anything that is not a menu.
