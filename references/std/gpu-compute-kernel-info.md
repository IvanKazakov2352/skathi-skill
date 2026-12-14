# ComputeKernelInfo

> An `IComputeKernel`: the entry point the build wrote for it, its bind group and its workgroup size.

Source: https://skathi.land/std/gpu-compute-kernel-info/

- Kind: Type (skathi:gpu)
- Status in Skathi: Declared in SDK
- Skathi only: not part of the web platform. A browser has no such module, and an import of it fails there.
- In workers: A worker can import it. There `loadShader()` makes the shader's module and layouts on the worker's own device, and structs, writers, `GpuTimer`, `readBuffer()` and `readTexture()` work as on the page. A worker imports `.slang` files as the page does. [Workers](../guides/workers.md)
- Editions: Desktop only. [Editions](../guides/editions.md)

## Syntax

```ts
import type { ComputeKernelInfo } from "skathi:gpu";

export interface ComputeKernelInfo {
    readonly kind: "compute";
    readonly group: string | null;
    readonly entryPoint: string;
    readonly workgroupSize: readonly [
        number,
        number,
        number
    ];
}
```
