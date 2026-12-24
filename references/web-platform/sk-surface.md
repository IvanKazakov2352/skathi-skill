# <sk-surface>

> Shows frames that native code renders, composited like any other element.

Source: https://skathi.land/web-platform/sk-surface/

- Kind: Element (Graphics and media)
- Status in Skathi: Partial since 0.4.0
- Platforms: Windows: supported, macOS: supported, Linux: partial
- Skathi only: not part of the web platform. A browser does not have it, and code that uses it fails there.

## Behavior

- The embedding program presents frames to the surface named by the `name` attribute: `skathi::surface(name)` in Rust, from any thread. The newest frame wins; the element picks it up on its next paint, and only while it is visible.
- On Windows a frame can be a D3D11 or D3D12 texture on the renderer's own device (copied on the GPU, after a GPU wait on the producer's fence for D3D12), or a shared texture from another device, API (D3D11, D3D12, Vulkan) or process, synchronised with a keyed mutex or a shared fence. On macOS it can be a Metal texture on the renderer's device (copied after a GPU wait on the producer's `MTLSharedEvent`), an IOSurface from another device or process, or a CVPixelBuffer (BGRA, or 4:2:0 converted on the GPU). CPU BGRA frames work on every platform.
- `object-fit` (default `contain`), `object-position`, `border-radius`, `overflow` clipping, transforms, opacity and z-order apply as on `<video>`. The box is 300 × 150 unless CSS sizes it.
- `surfaceresize` reports the painted content box in physical pixels (`width`, `height`, `devicePixelRatio`), so the producer can render at the size shown. `surfaceready` fires when the first frame shows, `surfacelost` when the frame goes (`reason`: `cleared` or `device`).
- `surfacedisplaychange` reports the screen's `headroom` and `potentialHeadroom` (1 is SDR white), `refreshRate`, `sdrWhiteNits`, `hdr` and `variableRefresh`. `hdrCapable` reports whether the display supports HDR, even when disabled, or `null` if unknown. `outputHdr` says whether the window draws HDR now.
- A press focuses the surface unless it has the `nofocus` attribute, and `requestPointerLock()` works on it. The embedding program can hear its keys, pointer and wheel in Rust, ahead of the page.

## Examples

### Show a native player under Vue controls

The embedder renders into `host.surface("player")` and gives the app `resize` and `toggle` in its `"player"` [native module](../embedding/native-modules.md); the controls are ordinary elements over it.

```vue
<script setup lang="ts">
import { resize, toggle } from "native:player";

function resized(e: SkSurfaceEvent) {
  resize(e.width, e.height);
}
</script>

<template>
  <div class="player">
    <sk-surface name="player" class="video" @surfaceresize="resized" />
    <div class="controls"><button @click="toggle()">Play</button></div>
  </div>
</template>
```

## Edge cases

- Several elements with one `name` show the same frame. The size the producer sees is the largest of them.
- A frame presented while the element is hidden, scrolled out of its clip or `display: none` is not uploaded. The newest one shows when it becomes visible.
- After a GPU device loss the frame is gone and `surfacelost` fires with `reason: "device"`; the producer recreates its textures on the new device.

## Limitations

- On Linux frames are CPU only: its GPU path (dmabuf) is not there yet, and `surfacedisplaychange` does not fire.
- Alpha is straight, not premultiplied. Frames are BGRA8, or half-float RGBA on a surface set to `Rgba16Float`: clipped at SDR white in a standard window, and up to the element's `dynamic-range-limit` in a window drawing HDR (Windows and macOS).

## Related

- [<video>](video.md)
- [Canvas 2D](canvas-2d.md)
