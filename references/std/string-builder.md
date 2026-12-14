# StringBuilder

> Text put together from many parts in one buffer the host keeps.

Source: https://skathi.land/std/string-builder/

- Kind: Class (skathi:text)
- Status in Skathi: Supported since 0.7.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. A browser has no such module, and an import of it fails there.
- In workers: A worker can import it. [Workers](../guides/workers.md)
- [Rust source](https://github.com/argon-chat/skathi/blob/master/crates/sk-app/src/stdlib/text.rs)

## Syntax

```ts
import { StringBuilder } from "skathi:text";

new StringBuilder(initial?: string)

readonly builder.length: number
builder.append(value: unknown): this
builder.appendLine(value?: unknown): this
builder.appendAll(parts: readonly unknown[], separator?: string): this
builder.insert(index: number, text: string): this
builder.clear(): void
builder.toString(): string
```

| Parameter | Type | Description |
| --- | --- | --- |
| `initial` | `string` | The text to start from. Empty by default. |

## Behavior

- `append(value)` adds `String(value)`, as `+=` would: a number, `null` or an object with `toString()` is converted.
- `appendLine(value)` adds the value, when one is given, and then `\n`.
- `appendAll(parts, separator)` adds every element of an array in one call into the host, with the separator between them. This is the method to use in a loop of thousands of parts: one call instead of one per part.
- `insert(index, text)` puts text at a position from 0 to `length`.
- For a handful of concatenations `+=` and a template literal are as fast: the engine joins strings lazily. A builder pays off when the parts are many, when text is inserted in the middle, or when the same buffer is filled and cleared again and again.
- Lengths and positions are in UTF-16 code units, as `string.length` and `indexOf()` are, so they can be passed to `slice()`.
- `StringComparer`, `StringTokenizer` and `Unicode` (collation, word and sentence boundaries, normalization and character properties) are not in this module yet. Use `Intl.Collator`, `Intl.Segmenter` and `String.prototype.normalize()` until they are.

## Examples

### Build a CSV file

```ts
import { StringBuilder } from "skathi:text";

const csv = new StringBuilder();
csv.appendAll(["id", "name", "total"], ",").appendLine();
for (const row of rows) {
  csv.appendAll([row.id, row.name, row.total], ",").appendLine();
}
csv.length; // in UTF-16 code units
const file = csv.toString();
```

## Edge cases

- `RangeError`: `insert()` at an index past `length`, or a text that would be longer than a string can be (2^31 - 1 code units).
- `TypeError`: `initial`, the separator or the text given to `insert()` is not a string.

## Related

- [StringWriter](string-writer.md)
- [StringReader](string-reader.md)
