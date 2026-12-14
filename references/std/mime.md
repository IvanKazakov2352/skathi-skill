# Mime

> Finds a MIME type from a file name or from a file's first bytes, lists a type's extensions, and tests a type against an accept list.

Source: https://skathi.land/std/mime/

- Kind: Namespace (skathi:encoding)
- Status in Skathi: Supported since 0.7.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. A browser has no such module, and an import of it fails there.
- In workers: A worker can import it. [Workers](../guides/workers.md)

## Syntax

```ts
import { Mime } from "skathi:encoding";

/** The type for a file name or path by its extension, as `File.type` gives it; `""` when unknown. */
Mime.fromName(name: string): string
/** The extensions of a type, without the dot, the usual one first. `image/*` lists them all. */
Mime.extensions(type: string): string[]
/** The type a file's first bytes show, or `null`. A few dozen bytes are enough for most formats. */
Mime.sniff(bytes: BufferSource): string | null
/** Whether `type` fits an accept list such as `"image/*, .pdf"`. */
Mime.matches(type: string, accept: string): boolean
```

| Parameter | Type | Description |
| --- | --- | --- |
| `name` | `string` | `fromName`: a file name or a path. Only the extension is read. |
| `type` | `string` | A MIME type such as `image/png`. `extensions` also takes a `type/*` pattern. |
| `bytes` | `BufferSource` | `sniff`: the start of a file's content. |
| `accept` | `string` | `matches`: a comma-separated list of types, `type/*` patterns, `*/*` and extensions with a dot, such as `"image/*, .pdf"`. |

## Behavior

- `fromName` answers from the table behind `File.type` and local `fetch()`, so the three agree. The extension is matched in any case: `photo.PNG` is `image/png`.
- `extensions("image/*")` lists the extensions of every `image/` type. An unknown type, a malformed one and `*/*` give an empty array.
- `sniff` reads the signature in a file's first bytes. A few dozen bytes are enough for most formats. It does not look at a file name.
- `sniff` knows these signatures. Images: PNG, JPEG, GIF, BMP, ICO, WebP, AVIF, HEIC, SVG. Audio: MP3, FLAC, WAV, AIFF, MIDI, M4A, Ogg (as `application/ogg`). Video: MP4, QuickTime, WebM, Matroska, AVI. Fonts: WOFF, WOFF2, TTF, OTF, TTC. Archives: ZIP, gzip, RAR, 7z, xz, Zstandard, bzip2. Others: PDF, PostScript, WebAssembly, SQLite 3, XML, HTML.
- `sniff` reports a format built on ZIP, such as `.docx`, as `application/zip`. Plain text is `text/plain` only when it starts with a byte order mark; without one it is `null`.
- `matches` ignores case and a type's parameters: `image/PNG; q=1` fits `image/*`. An extension entry fits when it is one of the type's extensions.
- `Mime.extensions` on Windows also asks the registry for a type the table does not know. The rest is the same on every platform.

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `fromName(name)` | Supported | 0.7.0 | The type for the extension, as `File.type` gives it. `""` when unknown. |
| `extensions(type)` | Supported | 0.7.0 | The extensions of a type, without the dot, the usual one first. |
| `sniff(bytes)` | Supported | 0.7.0 | The type the first bytes show, or `null`. |
| `matches(type, accept)` | Supported | 0.7.0 | Whether `type` fits the accept list. |

## Examples

### Name, content and accept list

```ts
import { Mime } from "skathi:encoding";

Mime.fromName("dir/photo.PNG"); // "image/png"
Mime.fromName("noext"); // ""
Mime.extensions("image/jpeg").includes("jpg"); // true

const png = new Uint8Array([0x89, 0x50, 0x4e, 0x47, 0x0d, 0x0a, 0x1a, 0x0a, 0, 0]);
Mime.sniff(png); // "image/png"
Mime.sniff(new TextEncoder().encode("plain")); // null

Mime.matches("image/png", "text/html, image/*"); // true
Mime.matches("image/png", "image/*, .pdf"); // true
Mime.matches("image/png", ".gif"); // false
```

### Check a file by its content, then by its name

```ts
import { Mime } from "skathi:encoding";

export function isAcceptedImage(name: string, content: Uint8Array): boolean {
  const type = Mime.sniff(content.subarray(0, 64)) ?? Mime.fromName(name);
  return Mime.matches(type, "image/png, image/jpeg, image/webp");
}
```

## Edge cases

- `matches` returns `false` for a `type` that is not a MIME type, the empty string included.
- A `name`, `type` or `accept` that is not a string throws a `TypeError`.
- A `bytes` argument that is not an `ArrayBuffer`, a typed array or a `DataView` throws a `TypeError`.

## Related

- [Encoding](encoding.md)
- [Hex](hex.md)
