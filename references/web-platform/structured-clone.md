# structuredClone

> Deep-copies a value with the structured clone algorithm.

Source: https://skathi.land/web-platform/structured-clone/

- Kind: Function (Language and scheduling)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- MDN: https://developer.mozilla.org/docs/Web/API/Window/structuredClone

## Syntax

```ts
structuredClone<T>(value: T, options?: StructuredSerializeOptions): T
```

## Behavior

- `FileSystemHandle` objects can be cloned too.
- `{ transfer }` moves `ArrayBuffer`s, `MessagePort`s and `ImageBitmap`s instead of copying them.

## Examples

### Snapshot a Vue form for undo

A reactive object is a `Proxy`, which cannot be cloned; `toRaw` hands over the plain object.

```ts
import { reactive, toRaw } from "vue";

const form = reactive({ title: "", tags: [] as string[], due: new Date() });
const history: (typeof form)[] = [];

export function checkpoint() {
  history.push(structuredClone(toRaw(form)));
}

export function undo() {
  const previous = history.pop();
  if (previous) Object.assign(form, previous);
}
```

### Hand a large buffer to a consumer without copying it twice

After the transfer the original buffer is detached and its `byteLength` is `0`.

```ts
export function takeFrame(pixels: ArrayBuffer) {
  const owned = structuredClone(pixels, { transfer: [pixels] });
  console.log(pixels.byteLength, owned.byteLength);
  return owned;
}
```

## Edge cases

- A `Proxy`, including any Vue `reactive()` object, throws a `DataCloneError` (`A Proxy could not be cloned.`); so do functions, promises and symbols.
- Class instances come back as plain objects; `Date`, `Map`, `Set`, `RegExp`, typed arrays, `Blob`, `File` and `Error` objects keep their type.
- Cycles and shared references are preserved: an object reachable twice is cloned once.
- A graph too deep to walk throws a `RangeError`, as in a browser, instead of crashing the process.
- Transferring an `ArrayBuffer` that is already detached throws a `DataCloneError`; any failure leaves every listed buffer intact.

## Types

### StructuredSerializeOptions

```ts
interface StructuredSerializeOptions {
    transfer?: Transferable[];
}
```

## Related

- [File System Access](file-system-access.md)
