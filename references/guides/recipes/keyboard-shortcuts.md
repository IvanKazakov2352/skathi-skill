# Keyboard shortcuts

> Recipes for shortcuts: show the window on a global shortcut, and bind and display a shortcut with keymaps and SkKbd, from keys to mouse and gamepad buttons.

Source: https://skathi.land/guides/recipes/keyboard-shortcuts/


A shortcut that works while another app has the focus, and shortcuts inside the app that bind an action and show their keys. The TypeScript recipes work in both Vue and Svelte apps. Call them where the app starts and keep
template state in a `ref` or `$state`. Component examples have a tab for each framework.

## Show the window on a global shortcut

[`appHotkeys`](../../app-api/app-hotkeys.md) fires while another app has the focus. Keys are Windows
virtual-key codes on every platform, so the same binding works on macOS.

```ts title="showHotkey.ts"
import { appHotkeys, appWindow } from "skathi:app";

const CTRL = 0xa2;
const SHIFT = 0xa0;
const SPACE = 0x20;

export function showOnHotkey(): () => void {
  if (!appHotkeys.available) return () => {};
  appHotkeys.setBindings([
    {
      id: "show",
      chord: {
        buttons: [
          { device: 0, code: CTRL },
          { device: 0, code: SHIFT },
          { device: 0, code: SPACE },
        ],
      },
    },
  ]);
  return appHotkeys.onFired((event) => {
    if (event.id === "show" && event.phase === "down") appWindow.show();
  });
}
```

Call the function it returns to stop listening. On macOS the user has to grant Accessibility access
first: [`appHotkeys.status()`](../../app-api/hotkeys-status.md) says whether they have. Let the user choose
the chord with [`captureOnce()`](../../app-api/hotkeys-capture-once.md) when the default can collide with
another app's.

## Display a keyboard shortcut

`SkKbd` draws a shortcut with a single accessible name. `Mod` shows Command on macOS and Control on Windows and Linux.
Explicit `Ctrl` always means Control. Use `variant="plain"` for a compact menu hint. The component is presentational.
Attach the keyboard handler and any `aria-keyshortcuts` attribute to the control that performs the action.

```vue title="ShortcutKeys.vue"
<script setup lang="ts">
import { defineKeymap, SkKbd, type HotkeyChord, type SkKeyMap } from "@skathi-native/runtime";
import { onScopeDispose, ref } from "vue";

defineProps<{ recorded?: HotkeyChord }>();
const find: SkKeyMap = defineKeymap({ keys: ["Mod", { code: "KeyF" }], scope: "app", suppress: true });
const presses = ref(0);
onScopeDispose(find.bind(() => presses.value++));
</script>

<template>
  <SkKbd :map="find" /> <output>{{ presses }}</output>
  <SkKbd keys="Mod+Shift+P" />
  <SkKbd :keys="{ sequence: ['Mod+K', 'Mod+C'] }" />
  <SkKbd :keys="{ alternatives: [['Mod', '+'], 'Mod+NumpadAdd'] }" />
  <SkKbd :keys="recorded" variant="plain" />
  <SkKbd :keys="['Mod', { mouse: 'wheel-up' }]" />
  <SkKbd :keys="{ alternatives: ['Enter', { gamepad: 'south' }] }" gamepad-layout="playstation" />
</template>
```

```svelte title="ShortcutKeys.svelte"
<script lang="ts">
  import { defineKeymap, SkKbd, type HotkeyChord, type SkKeyMap } from "@skathi-native/runtime/svelte";
  import { onMount } from "svelte";

  let { recorded }: { recorded?: HotkeyChord } = $props();
  const find: SkKeyMap = defineKeymap({ keys: ["Mod", { code: "KeyF" }], scope: "app", suppress: true });
  let presses = $state(0);
  onMount(() => find.bind(() => presses++));
</script>

<SkKbd map={find} /> <output>{presses}</output>
<SkKbd keys="Mod+Shift+P" />
<SkKbd keys={{ sequence: ["Mod+K", "Mod+C"] }} />
<SkKbd keys={{ alternatives: [["Mod", "+"], "Mod+NumpadAdd"] }} />
<SkKbd keys={recorded} variant="plain" />
<SkKbd keys={["Mod", { mouse: "wheel-up" }]} />
<SkKbd keys={{ alternatives: ["Enter", { gamepad: "south" }] }} gamepadLayout="playstation" />
```

`defineKeymap({ keys: ["Mod", { code: "KeyQ" }], scope: "app" })` returns a `SkKeyMap`. Pass it to
`<SkKbd :map="command" />` in Vue or `<SkKbd map={command} />` in Svelte. One command can have several hints.
Call `command.bind(handler)` once where the action lives and keep its returned disposer. The default `app` scope
uses events in the app's focused window. It ignores key repeats, composition, and bare shortcuts in text fields
unless you set `allowInEditable: true` for text fields. Set `suppress: true` to consume a match.

A physical code follows the current input source. The same `KeyQ` position displays **Q** on US QWERTY,
**Й** on Russian ЙЦУКЕН and **A** on French AZERTY. Switching the OS keyboard layout refreshes mounted hints.
The string `"Mod+KeyQ"` is equivalent. Use `"Mod+Q"` for a literal character binding. The `platform` prop
controls modifier conventions independently of the active keyboard layout.

Choose `scope: "global"` to activate a physical keyboard or mouse chord even when another app has focus
on Windows or macOS. Global maps share the native hotkey service with `appHotkeys.setBindings()` and have
independent lifetimes. They accept simultaneous chords, alternatives and recorded `HotkeyChord` values.
Use app scope for successive chords, wheel gestures and controller buttons. For example,
`defineKeymap({ keys: { alternatives: ["Enter", { gamepad: "south" }] } })` runs the same action
on Enter or the lower face button. Buttons in one gamepad chord or sequence belong to the same controller.
Unplugging the controller cancels a held command.
Set `mousePrimary: "right"` on the map when the right button acts as primary. Its handler and hints then use the same convention.

In a chord, an array lists simultaneous keys literally, including `+`, a space, or a character from another alphabet.
Use `sequence` for successive chords and `alternatives` for different ways to perform a command. Each alternative
can itself be a sequence. Passing a captured `HotkeyChord` preserves modifier sides, mouse buttons, and keypad keys.
Passing `null` leaves the label empty.

The default platform follows the device. Set `platform` to `windows`, `macos`, or `linux` to preview another platform.
For a captured key the component uses its current layout legend when available and falls back to its stable identity,
such as `VK 0xBA` or `Scan 0xE012`. Override a captured key's legend through `labels.keys`, for example
`{ keys: { "VK 0xBA": "Ж" } }`.

### Handle presses, clicks, and holds

Use `map.on(event, handler)` to subscribe to a gesture. Each call returns its own unsubscribe function.
`bind(handler)` is shorthand for `on("down", handler)`. Enable or disable the whole map to keep its
subscriptions while a tool, panel, or game mode is inactive.

```ts title="shortcutGestures.ts"
import { defineKeymap } from "@skathi-native/runtime";

export function bindPreview(actions: { isOpen(): boolean; select(): void; open(): void; showDetails(): void }) {
  const shortcut = defineKeymap({
    keys: { alternatives: ["F2", { mouse: "back" }] },
    when: () => actions.isOpen(),
    doubleClickMs: 400,
    holdMs: 600,
  });
  const off = [
    shortcut.on("click", () => actions.select()),
    shortcut.on("doubleClick", () => actions.open()),
    shortcut.on("hold", () => actions.showDetails()),
  ];
  return {
    shortcut,
    pause: shortcut.disable,
    resume: shortcut.enable,
    dispose: () => off.forEach((unsubscribe) => unsubscribe()),
  };
}
```

| Event         | When the handler runs                                                                                                                                                                                     |
| ------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `down`        | As soon as the final chord matches. Holding a key through auto-repeat gives one down.                                                                                                                     |
| `up`          | When a required button is released. An interrupted hold also receives an up with `event.cancelled` set to `true`. Use this for push-to-talk cleanup.                                                      |
| `press`       | Immediately after each completed release, including a hold or either press in a double click.                                                                                                             |
| `click`       | Once for a single activation. Delivery is immediate unless the map also has a `doubleClick` listener.                                                                                                     |
| `doubleClick` | Two completed activations of the same alternative within `doubleClickMs`. The pair consumes both single clicks. Local mouse clicks must use the same target and stay within four CSS pixels on each axis. |
| `hold`        | Once after `holdMs` with the chord still held. A recognized hold consumes the click.                                                                                                                      |

`holdMs` defaults to 500 ms and `doubleClickMs` to the system's double-click time ([`os.doubleClickInterval`](../../std/os.md)). Keyboard shortcuts support the same gestures as mouse buttons.
A wheel step completes immediately. For a sequence, the gesture begins when its last chord matches.
Overlapping alternatives keep the command down until the last active alternative is released.
The handler receives the map, the event type, the zero-based `alternative` index, and the originating
DOM event in `originalEvent` when available. Pass `{ once: true }` as the third argument to `on` for a one-shot listener.
Give one listener its own condition with `map.on("press", handler, { when: () => selection.length > 0 })`.
You can combine `when` with `once` to run on the first qualifying event. A conditional double-click listener
delays a single click only when its predicate passes.

`disable()` cancels pending clicks and holds. It releases a global registration back to the OS.
`enable()` resumes with a fresh gesture. Use the `when` predicate for live application state such as an
active tool. App shortcuts check it before consuming input. For global shortcuts the native hook applies
`suppress` before JavaScript receives the event. Disable the map to let other apps receive that chord.

### Mouse and gamepad buttons

A mouse keycap highlights the button or wheel direction on a mouse outline. Use `{ mouse: event.button }` with a
DOM mouse event, or name the input: `primary`, `secondary`, `middle`, `back`, `forward`, `left`, `right`, or
`wheel-up`, `wheel-down`, `wheel-left`, `wheel-right`. Set `mousePrimary="right"` to put the logical primary button
on the right in the diagram. Physical left and right and captured `HotkeyChord` buttons keep their identity.
A DOM middle click has `button === 1`. Its `appHotkeys` mouse code is `3`. Pass each API's value in its own shape.

For a controller, use a physical position such as `{ gamepad: "south" }`, `"left-trigger"`, `"left-stick"` (a press),
or `"dpad-up"`. The default generic layout marks the position. Pass a `skathi:gamepad` controller
as `<SkKbd :controller="pad" :keys="keys" />` in Vue or `<SkKbd controller={pad} {keys} />` in
Svelte to display its Xbox, PlayStation, Nintendo or Steam legends. An identified DualShock 4 shows
Share and a DualSense shows Create. Set `gamepadLayout` to preview a layout explicitly, or override
individual legends through `labels.keys`.

The numeric form accepts a zero-based button index and its mapping. Use `{ gamepad: index, mapping: pad.mapping }`
when iterating a native controller's `buttonValues` or a web `Gamepad`'s `buttons`. With `"standard"`, indices 0–16 select
the standard positions. An omitted or unrecognized mapping, or an extra button, gives a raw label such as `Pad 17`.
Customize that label with `labels.keys.GamepadButton17`. These prompts can be rendered from saved bindings.
The position numbers follow the [W3C standard gamepad mapping](https://www.w3.org/TR/gamepad/#remapping).
Read controller state with [`navigator.getGamepads()`](../../web-platform/gamepad.md).

### Customize shortcut styles, symbols, and fonts

This hint shows **↵** for Enter and **✕** for the controller's south face button. On Windows its accessible
name is “Control plus Enter, or Cross button”. The same keymap can appear elsewhere with the default styling.

```vue title="StyledShortcut.vue"
<script setup lang="ts">
import { defineKeymap, SkKbd, type SkKbdLabels } from "@skathi-native/runtime";

const confirm = defineKeymap({ keys: { alternatives: ["Mod+Enter", { gamepad: "south" }] } });
const labels: SkKbdLabels = {
  keys: {
    Enter: { text: "↵", label: "Enter" },
    "Gamepad:south": { text: "✕", label: "Cross button" },
  },
};
</script>

<template>
  <div class="command-hints">
    <SkKbd :map="confirm" :labels="labels" />
  </div>
</template>

<style scoped>
.command-hints :deep(.sk-kbd) {
  font-family: "IBM Plex Mono", monospace;
  font-size: 14px;
  line-height: 20px;
}
.command-hints :deep(.sk-kbd-key) {
  padding: 2px 7px;
  border: 1px solid #55647a;
  border-radius: 6px;
  background-color: #202938;
  color: #f3f6fa;
}
.command-hints :deep(.sk-kbd-key[data-device="gamepad"] .sk-kbd-glyph) {
  display: none;
}
</style>
```

```svelte title="StyledShortcut.svelte"
<script lang="ts">
  import { defineKeymap, SkKbd, type SkKbdLabels } from "@skathi-native/runtime/svelte";

  const confirm = defineKeymap({ keys: { alternatives: ["Mod+Enter", { gamepad: "south" }] } });
  const labels: SkKbdLabels = {
    keys: {
      Enter: { text: "↵", label: "Enter" },
      "Gamepad:south": { text: "✕", label: "Cross button" },
    },
  };
</script>

<div class="command-hints">
  <SkKbd map={confirm} {labels} />
</div>

<style>
  .command-hints :global(.sk-kbd) {
    font-family: "IBM Plex Mono", monospace;
    font-size: 14px;
    line-height: 20px;
  }
  .command-hints :global(.sk-kbd-key) {
    padding: 2px 7px;
    border: 1px solid #55647a;
    border-radius: 6px;
    background-color: #202938;
    color: #f3f6fa;
  }
  .command-hints :global(.sk-kbd-key[data-device="gamepad"]) :global(.sk-kbd-glyph) {
    display: none;
  }
</style>
```

Set an entry in `labels.keys` to a string to use the same text on screen and in the accessible name. Use
`{ text, label }` when the keycap shows a symbol. Each entry uses the key's canonical name, such as `Enter`,
`MouseBack`, or `Gamepad:south`. For `Mod`, override `Meta` on macOS and `Control` on Windows and Linux.
An override for a physical code such as `KeyQ` fixes its legend across keyboard layouts. Leave that entry out
to follow the active layout.

To translate connectors, set `labels.then` and `labels.or` for both display and speech. `labels.plus`
supplies the spoken word between simultaneous keys. The visible chord uses the platform's punctuation.
Set `aria-label` on `SkKbd` to supply the complete accessible name yourself.

In a shared stylesheet, give `SkKbd` a class to style one hint, or target `.sk-kbd` to theme every hint.
The examples use a wrapper and Vue's `:deep()` or Svelte's `:global()` so their scoped styles reach the
elements inside the component.

| Selector                          | What it styles                                                                                                                                                   |
| --------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `.sk-kbd`                         | The whole hint. Set `font-family`, `font-size`, and `line-height` here. Its `gap` separates chords and alternatives.                                             |
| `.sk-kbd-step`                    | One simultaneous chord. Its `gap` controls the spacing inside the chord.                                                                                         |
| `.sk-kbd-key`                     | Each keycap's background, border, padding, and font weight. Use `[data-device="mouse"]` or `[data-device="gamepad"]` on this element for device-specific styles. |
| `.sk-kbd-glyph`                   | The built-in mouse or controller diagram. It uses `currentColor`. Hide it when a custom symbol supplies the whole icon.                                          |
| `.sk-kbd-join`, `.sk-kbd-between` | The visible join inside a chord and the words between chords or alternatives, respectively.                                                                      |

With `variant="plain"`, style the root, steps, and between-chord words. Each step draws its keys as text.
Use `.sk-kbd[data-scope="global"]` to give hints for global keymaps their own styling.

To use an icon font, put `pad-icons.ttf` in a `fonts` directory next to the stylesheet and import the stylesheet in the app.
If the font maps its cross icon to `U+E001`, change the example's `Gamepad:south` entry to
`{ text: "\uE001", label: "Cross button" }`. The range lets the other characters use the text font.

```css
@font-face {
  font-family: "Pad Icons";
  src: url("./fonts/pad-icons.ttf") format("truetype");
  unicode-range: U+E001;
}

.command-hints .sk-kbd-key[data-device="gamepad"] {
  font-family: "Pad Icons", monospace;
}
```

You can bundle a text font the same way. Set its family first in the `.sk-kbd` font stack.
See the [`@font-face` reference](../../css/at-font-face.md) for supported sources and formats.
