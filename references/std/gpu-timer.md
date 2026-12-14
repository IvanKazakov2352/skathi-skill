# GpuTimer

> Measures how long render and compute passes take on the GPU, with timestamp queries.

Source: https://skathi.land/std/gpu-timer/

- Kind: Class (skathi:gpu)
- Status in Skathi: Supported since 0.7.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. A browser has no such module, and an import of it fails there.
- In workers: A worker can import it. There `loadShader()` makes the shader's module and layouts on the worker's own device, and structs, writers, `GpuTimer`, `readBuffer()` and `readTexture()` work as on the page. A worker imports `.slang` files as the page does. [Workers](../guides/workers.md)
- Editions: Desktop only. [Editions](../guides/editions.md)

## Syntax

```ts
import { GpuTimer } from "skathi:gpu";

new GpuTimer(device: GPUDevice, options?: { passes?: number })

readonly timer.enabled: boolean
timer.pass(label: string): { timestampWrites?: GPURenderPassTimestampWrites }
timer.resolve(encoder: GPUCommandEncoder): void
timer.collect(): Promise<GpuTimes | null>
timer.last: GpuTimes | null
timer.destroy(): void

interface GpuTimes {
  total: number;
  passes: { label: string; ms: number }[];
}
```

## Behavior

- A timer on a device that was not requested with the `timestamp-query` feature is disabled: `enabled` is `false`, every call does nothing and `last` stays `null`. The same code runs where timing is possible and where it is not.
- A frame goes in three steps. `pass(label)` gives an object to spread into the descriptor of each pass to time. `resolve(encoder)` records the readout at the end of the frame, into an encoder that is submitted after it. `collect()`, called after `queue.submit()`, reads the times back.
- The times arrive a frame or two late, since reading from the GPU is asynchronous. `collect()` resolves with them and leaves them in `last`.
- `total` is the time from the start of the first timed pass to the end of the last, in milliseconds. `passes` has one entry for each label, the longest first; passes that share a label are summed.
- `passes` in the options is how many passes one frame can time, 64 by default. `pass()` gives an empty object past that, and the pass runs untimed.
- Up to three frames can be on their way back at once. A frame resolved while all three are still out is not timed.
- This is the time the GPU spent, which a clock in JS cannot see: `queue.submit()` returns before the work is done.

## Examples

### Time two passes of a frame

```ts
import { GpuTimer } from "skathi:gpu";

declare const adapter: GPUAdapter;
declare const view: GPUTextureView;
declare function drawScene(pass: GPURenderPassEncoder): void;
declare function drawUi(pass: GPURenderPassEncoder): void;

const timed = adapter.features.has("timestamp-query");
const device = await adapter.requestDevice({ requiredFeatures: timed ? ["timestamp-query"] : [] });
const timer = new GpuTimer(device);

export function frame(): void {
  const encoder = device.createCommandEncoder();

  const scene = encoder.beginRenderPass({
    colorAttachments: [{ view, loadOp: "clear", storeOp: "store" }],
    ...timer.pass("scene"),
  });
  drawScene(scene);
  scene.end();

  const ui = encoder.beginRenderPass({
    colorAttachments: [{ view, loadOp: "load", storeOp: "store" }],
    ...timer.pass("ui"),
  });
  drawUi(ui);
  ui.end();

  timer.resolve(encoder);
  device.queue.submit([encoder.finish()]);
  void timer.collect();

  const times = timer.last;
  if (times) console.log(times.total.toFixed(2), "ms on the GPU", times.passes);
}
```

## Types

### GpuTimes

```ts
/// <reference types="@webgpu/types" />
// The parts of `skathi:gpu` that talk to a device: pass timing and reading back.
export interface GpuTimes {
    /** From the start of the first timed pass to the end of the last, in milliseconds. */
    total: number;
    /** The time of each label, the longest first. Passes with one label are summed. */
    passes: {
        label: string;
        ms: number;
    }[];
}
```

## Related

- [readTexture()](read-texture.md)
- [struct()](struct.md)
