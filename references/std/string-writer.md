# StringWriter

> A sink for text: write, write a line, and take the whole text at the end.

Source: https://skathi.land/std/string-writer/

- Kind: Class (skathi:text)
- Status in Skathi: Supported since 0.7.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. A browser has no such module, and an import of it fails there.
- In workers: A worker can import it. [Workers](../guides/workers.md)
- [Rust source](https://github.com/argon-chat/skathi/blob/master/crates/sk-app/src/stdlib/text.rs)

## Syntax

```ts
import { StringWriter } from "skathi:text";

new StringWriter()

readonly writer.length: number
writer.write(value: unknown): void
writer.writeLine(value?: unknown): void
writer.writeAll(parts: readonly unknown[], separator?: string): void
writer.toString(): string
```

## Behavior

- The same buffer as a [`StringBuilder`](string-builder.md) under the names an output has. Take one as a parameter in code that prints (a report, a serializer, generated source), so that the caller decides where the text goes.
- `write(value)` adds `String(value)`. `writeLine(value)` adds the value, when one is given, and `\n`. `writeAll(parts, separator)` adds every element of an array in one call.
- Lengths and positions are in UTF-16 code units, as `string.length` and `indexOf()` are, so they can be passed to `slice()`.

## Examples

### A function that prints into whatever it is given

```ts
import { StringWriter } from "skathi:text";

function printTree(node: TreeNode, out: StringWriter, depth = 0) {
  out.writeLine("  ".repeat(depth) + node.name);
  for (const child of node.children) printTree(child, out, depth + 1);
}

const out = new StringWriter();
printTree(root, out);
console.log(out.toString());
```

## Edge cases

- `RangeError`: the text would be longer than a string can be (2^31 - 1 code units).

## Related

- [StringBuilder](string-builder.md)
- [StringReader](string-reader.md)
