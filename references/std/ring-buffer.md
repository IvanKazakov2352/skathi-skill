# RingBuffer

> Keeps the last `capacity` numbers pushed and drops the oldest when full.

Source: https://skathi.land/std/ring-buffer/

- Kind: Class (skathi:collections)
- Status in Skathi: Supported since 0.7.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. A browser has no such module, and an import of it fails there.
- In workers: A worker can import it. [Workers](../guides/workers.md)
- [Rust source](https://github.com/argon-chat/skathi/blob/master/crates/sk-app/src/stdlib/collections.rs)

## Syntax

```ts
import { RingBuffer } from "skathi:collections";

export interface RingBuffer extends Iterable<number> {
    readonly size: number;
    readonly capacity: number;
    readonly full: boolean;
    /** Returns the number it pushed out, when the buffer was full. */
    push(value: number): number | undefined;
    pushAll(values: readonly number[] | Float64Array): this;
    /** Takes the oldest. */
    shift(): number | undefined;
    /** From the oldest; a negative index counts from the newest. */
    at(index: number): number | undefined;
    clear(): void;
    toArray(): Float64Array;
}
new RingBuffer(capacity: number): RingBuffer
```

| Parameter | Type | Description |
| --- | --- | --- |
| `capacity` | `number` | The most numbers the buffer keeps. An integer from 1 to 2^28. |

## Behavior

- Use it for frame times, samples or a moving window.
- The buffer holds numbers only, as 64-bit floats. The host keeps the contents.
- `push(value)` adds a number. Once the buffer is full, it pushes out the oldest number and returns it; before that it returns `undefined`.
- `pushAll(values)` takes an array or a `Float64Array` and returns the buffer.
- `shift()` takes the oldest number out and returns it, or `undefined` when the buffer is empty.
- `at(index)` counts from the oldest. A negative index counts from the newest: `at(-1)` is the last number pushed.
- `toArray()` copies the contents into a `Float64Array`, oldest first. Iterating the buffer goes from the oldest as well, over a copy taken when the iteration starts.
- `size` is how many numbers it holds, `capacity` how many it can, and `full` whether the two are equal.

## Examples

### Push past the capacity

```ts
import { RingBuffer } from "skathi:collections";

const ring = new RingBuffer(3);
ring.push(1); // undefined
ring.push(2); // undefined
ring.push(3); // undefined
ring.push(4); // 1
ring.pushAll(new Float64Array([5, 6]));

[...ring]; // [4, 5, 6]
ring.at(0); // 4
ring.at(-1); // 6
ring.at(3); // undefined
ring.full; // true
ring.shift(); // 4
ring.size; // 2
```

### Average the last 120 frame times

```ts
import { RingBuffer } from "skathi:collections";

const frames = new RingBuffer(120);
let last = performance.now();

function onFrame(now: number): void {
  frames.push(now - last);
  last = now;
  requestAnimationFrame(onFrame);
}
requestAnimationFrame(onFrame);

export function averageFrameMs(): number {
  if (frames.size === 0) return 0;
  let sum = 0;
  for (const ms of frames) sum += ms;
  return sum / frames.size;
}
```

## Edge cases

- The constructor throws a `RangeError` when the capacity is not an integer from 1 to 2^28.
- `pushAll()` throws a `TypeError` when its argument is not an array or a `Float64Array`.
- `at()` returns `undefined` for an index outside the contents or one that is not an integer.

## Limitations

- `Deque`, `PriorityQueue`, the sorted and ordered maps, `LRUCache` and the other containers of arbitrary values are not in this module yet.

## Related

- [BitSet](bit-set.md)
- [Stopwatch](stopwatch.md)
