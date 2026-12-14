# LoadedComputeKernel

> The stage of a shader with an `IComputeKernel`, and the workgroups that cover a grid.

Source: https://skathi.land/std/gpu-loaded-compute-kernel/

- Kind: Type (skathi:gpu)
- Status in Skathi: Declared in SDK
- Skathi only: not part of the web platform. A browser has no such module, and an import of it fails there.
- In workers: A worker can import it. There `loadShader()` makes the shader's module and layouts on the worker's own device, and structs, writers, `GpuTimer`, `readBuffer()` and `readTexture()` work as on the page. A worker imports `.slang` files as the page does. [Workers](../guides/workers.md)
- Editions: Desktop only. [Editions](../guides/editions.md)

## Syntax

```ts
import type { LoadedComputeKernel } from "skathi:gpu";

export interface LoadedComputeKernel {
    readonly compute: PassStage;
    /** The workgroup counts that cover a grid of this size, each rounded up: `dispatchWorkgroups(...counts)`. */
    dispatchSize(width: number, height?: number, depth?: number): [
        number,
        number,
        number
    ];
}
```
