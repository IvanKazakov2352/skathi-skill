# StringReader

> A position in a string that moves forward by characters or by lines, without splitting the string first.

Source: https://skathi.land/std/string-reader/

- Kind: Class (skathi:text)
- Status in Skathi: Supported since 0.7.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. A browser has no such module, and an import of it fails there.
- In workers: A worker can import it. [Workers](../guides/workers.md)
- [Rust source](https://github.com/argon-chat/skathi/blob/master/crates/sk-app/src/stdlib/text.rs)

## Syntax

```ts
import { StringReader } from "skathi:text";

new StringReader(text: string)

readonly reader.position: number
readonly reader.length: number
reader.read(): string | undefined
reader.peek(): string | undefined
reader.readLine(): string | null
reader.readLines(max?: number): string[]
reader.readToEnd(): string
```

| Parameter | Type | Description |
| --- | --- | --- |
| `text` | `string` | The text to read. The reader keeps its own copy. |

## Behavior

- `read()` returns the next character and moves past it. A character outside the Basic Multilingual Plane, an emoji for example, comes as one string of two code units. `peek()` returns the same without moving. Both return `undefined` at the end.
- `readLine()` returns the next line without its ending, which may be `\n`, `\r\n` or `\r`, and `null` at the end. An empty line is `""`. A text that ends with a line ending does not have one more empty line after it.
- `readLines(max)` returns every line that is left, or at most `max` of them, in one call. For a large text read in portions this avoids making one array of all its lines, which `split("\n")` does.
- `readToEnd()` returns what is left and moves to the end.
- `position` is where the next read starts. Lengths and positions are in UTF-16 code units, as `string.length` and `indexOf()` are, so they can be passed to `slice()`.

## Examples

### Read a header, then the rest in portions

```ts
import { StringReader } from "skathi:text";

const reader = new StringReader(log);
const header = reader.readLine(); // "# exported 2026-11-21"

for (let lines = reader.readLines(500); lines.length; lines = reader.readLines(500)) {
  importBatch(lines);
  await nextFrame(); // the window keeps painting between portions
}
```

## Edge cases

- `TypeError`: `text` is not a string.
- `RangeError`: `max` is not a non-negative integer.

## Related

- [StringBuilder](string-builder.md)
- [StringWriter](string-writer.md)
