# ImageType

> What `ImageDecoder` reads: everything `ImageEncoder` writes, plus SVG and DDS.

Source: https://skathi.land/std/image-image-type/

- Kind: Type (skathi:image)
- Status in Skathi: Declared in SDK
- Skathi only: not part of the web platform. A browser has no such module, and an import of it fails there.
- In workers: A worker can import it. There decoding and encoding run on the same task threads as on the page and settle in the worker. [Workers](../guides/workers.md)

## Syntax

```ts
import type { ImageType } from "skathi:image";

export type ImageType = EncodableImageType | "image/svg+xml" | "image/vnd-ms.dds" | "image/vnd.ms-dds";
```
