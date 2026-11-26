# Drawing with a pen

> Read pressure, tilt, the eraser and the barrel button from a stylus with ordinary Pointer Events, and draw every reading of a stroke.

Source: https://skathi.land/guides/pen-input/


A stylus reaches the page as [Pointer Events](../web-platform/pointer-event.md), the same ones a browser fires, so a canvas drawing app written for the web runs unchanged. The pen has `pointerType: "pen"` and `pointerId` `2`; the mouse keeps `"mouse"` and `1`.

## A stroke

Capture the pointer on `pointerdown`, then draw each of the move's [coalesced events](../web-platform/pointer-event-get-coalesced-events.md). Skathi delivers one `pointermove` a frame, and a pen reports far more often than that: without the coalesced events, a quick stroke turns into a polyline.

```vue title="Sketch.vue"
<script setup lang="ts">
import { onMounted, ref } from "vue";

const canvas = ref<HTMLCanvasElement>();
let ctx: CanvasRenderingContext2D | null = null;
let last: PointerEvent | null = null;

onMounted(() => {
  const el = canvas.value!;
  el.width = el.clientWidth * devicePixelRatio;
  el.height = el.clientHeight * devicePixelRatio;
  ctx = el.getContext("2d");
  ctx?.scale(devicePixelRatio, devicePixelRatio);
});

function down(e: PointerEvent) {
  e.preventDefault();
  canvas.value!.setPointerCapture(e.pointerId);
  last = e;
}

function move(e: PointerEvent) {
  if (!last || !ctx) return;
  const erasing = (e.buttons & 32) !== 0;
  ctx.globalCompositeOperation = erasing ? "destination-out" : "source-over";
  ctx.lineCap = "round";
  for (const r of e.getCoalescedEvents()) {
    ctx.lineWidth = erasing ? 24 : 1 + 8 * r.pressure;
    ctx.beginPath();
    ctx.moveTo(last.offsetX, last.offsetY);
    ctx.lineTo(r.offsetX, r.offsetY);
    ctx.stroke();
    last = r;
  }
}
</script>

<template>
  <canvas
    ref="canvas"
    class="sketch"
    @pointerdown="down"
    @pointermove="move"
    @pointerup="last = null"
    @pointercancel="last = null"
    @contextmenu.prevent
  />
</template>

<style scoped>
.sketch {
  width: 100%;
  height: 400px;
  touch-action: none;
}
</style>
```

```svelte title="Sketch.svelte"
<script lang="ts">
  import { onMount } from "svelte";

  let canvas = $state<HTMLCanvasElement>();
  let ctx: CanvasRenderingContext2D | null = null;
  let last: PointerEvent | null = null;

  onMount(() => {
    const el = canvas!;
    el.width = el.clientWidth * devicePixelRatio;
    el.height = el.clientHeight * devicePixelRatio;
    ctx = el.getContext("2d");
    ctx?.scale(devicePixelRatio, devicePixelRatio);
  });

  function down(e: PointerEvent) {
    e.preventDefault();
    canvas!.setPointerCapture(e.pointerId);
    last = e;
  }

  function move(e: PointerEvent) {
    if (!last || !ctx) return;
    const erasing = (e.buttons & 32) !== 0;
    ctx.globalCompositeOperation = erasing ? "destination-out" : "source-over";
    ctx.lineCap = "round";
    for (const r of e.getCoalescedEvents()) {
      ctx.lineWidth = erasing ? 24 : 1 + 8 * r.pressure;
      ctx.beginPath();
      ctx.moveTo(last.offsetX, last.offsetY);
      ctx.lineTo(r.offsetX, r.offsetY);
      ctx.stroke();
      last = r;
    }
  }
</script>

<canvas
  bind:this={canvas}
  class="sketch"
  onpointerdown={down}
  onpointermove={move}
  onpointerup={() => (last = null)}
  onpointercancel={() => (last = null)}
  oncontextmenu={(e) => e.preventDefault()}
></canvas>

<style>
  .sketch {
    width: 100%;
    height: 400px;
    touch-action: none;
  }
</style>
```

Each coalesced event's `timeStamp` is when the pen took that reading, on the `performance.now()` clock, so a stroke's speed comes from the readings themselves rather than from frame times.

A move also carries [predicted events](../web-platform/pointer-event-get-predicted-events.md): where the pen is expected over the next 17 ms at most, from the Kalman predictor of Google's ink stroke modeler. It predicts less, or nothing, when it is unsure: early in a stroke, when the pen moves slowly, turns sharply or brakes. So the tail does not hook past a corner or past where the stroke stops. Drawn as a provisional tail that the next move replaces, they keep the line up with the tip instead of a frame behind it. They never go on the committed stroke.

`preventDefault()` on `pointerdown` keeps the `mousedown`, `mousemove` and `mouseup` that follow a pen's pointer events from firing, so the stroke selects no text and starts no drag. `touch-action: none` and a cancelled `contextmenu` keep the barrel button and the system's pen gestures out of the way, as in a browser.

## What the pen reports

| Member                                                                         | Pen                                                | Mouse                                       |
| ------------------------------------------------------------------------------ | -------------------------------------------------- | ------------------------------------------- |
| [`pressure`](../web-platform/pointer-event-pressure.md)                            | 0 to 1 while touching, `0` while hovering          | Force Touch pressure or `0.5` while pressed |
| [`tiltX`, `tiltY`](../web-platform/pointer-event-tilt-x.md)                        | Degrees, -90 to 90                                 | `0`                                         |
| [`altitudeAngle`, `azimuthAngle`](../web-platform/pointer-event-altitude-angle.md) | Radians, from the tilt                             | π/2 and `0`                                 |
| [`twist`](../web-platform/pointer-event-twist.md)                                  | Degrees, 0 to 359, where the pen reports it        | `0`                                         |
| [`tangentialPressure`](../web-platform/pointer-event-tangential-pressure.md)       | -1 to 1 on airbrush pens (macOS, Wayland)          | `0`                                         |
| `button` / `buttons`                                                           | Tip `0` / `1`, barrel `2` / `2`, eraser `5` / `32` | Left `0` / `1`, right `2` / `2`             |

A pen in range but off the surface fires `pointerover`, `pointerenter` and `pointermove` with `buttons` `0`, and `pointerout` and `pointerleave` when it leaves range.

A Force Touch trackpad reports `pointerType: "mouse"`. With the primary button down, the normal click stage covers 0 to 0.5 and the force-click stage covers 0.5 to 1. Holding the pointer still and pressing harder fires `pointermove`. Release gives 0. A mouse or trackpad without pressure readings gives 0.5 while pressed.

## Platforms

- **Windows**: pens arrive through `WM_POINTER` messages, with every reading Windows batched into one message. Press-and-hold right-click, flicks and the Windows Ink feedback ripples are off for Skathi windows. Windows reports no barrel pressure.
- **macOS**: AppKit's tablet events, including the eraser end and leaving proximity.
- **Linux**: Wayland compositors with the tablet protocol (`zwp_tablet_v2`). Under X11 a pen moves the core pointer and arrives as the mouse.

## Try it

`apps/pen-draw` draws pressure-sensitive strokes and shows the last pressure reading. Enable **Snap to grid** and cross a grid intersection, or drag the brush-width slider through its steps, to try tactile feedback. Build the host and run the app from a checkout. See [appHaptics](../app-api/app-haptics.md) for device support.

```sh
cargo build --target x86_64-pc-windows-msvc -p sk-app
bun sk dev apps/pen-draw
```

The devtools [`pen`](../devtools/scripting.md) command sends pen events through the host's input path without a pen, which is how the end-to-end tests check them.

## Trackpad zoom

A precision touchpad on Windows, a Mac trackpad, and Linux devices with Wayland pointer gestures or XInput 2.4 pinch events can zoom a canvas or an image. Handle [wheel](../web-platform/wheel-event.md) on the surface. A pinch sets `ctrlKey` and preserves Alt/Option, Shift and Meta. A physically held Ctrl also sets `ctrlKey`, so the same handler accepts Ctrl+mouse wheel.

```ts
viewer.addEventListener(
  "wheel",
  (event) => {
    if (!event.ctrlKey) return;
    event.preventDefault();
    const step = Math.exp(-event.deltaY / 100);
    if (event.altKey) zoomPicture(step);
    else resizeViewer(step);
  },
  { passive: false },
);
```

For a gesture with a beginning and an end, use [GestureEvent](../web-platform/gesture-event.md). `gesturestart` begins at scale 1. Each `gesturechange` reports the cumulative scale. On macOS, `gestureend` can carry one more change. Both events arrive before the corresponding Ctrl+wheel, so calling `preventDefault()` on the gesture event suppresses that wheel. Rotation is zero. Skathi leaves page scale and scroll offsets alone during a pinch. Windows Direct Manipulation recognizes precision touchpad contacts on this path. Two-finger touchscreen input depends on the platform producing a pinch.

To try it in the showcase, open **Media → Image**, pinch over the image and watch the zoom percentage. With DevTools you can send the same input using `pinch --scale 1.5 --at 120,90 --mods alt`.
