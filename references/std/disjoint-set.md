# DisjointSet

> Union-find over the elements `0..size`: tracks which of them are connected.

Source: https://skathi.land/std/disjoint-set/

- Kind: Class (skathi:collections)
- Status in Skathi: Supported since 0.7.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. A browser has no such module, and an import of it fails there.
- In workers: A worker can import it. [Workers](../guides/workers.md)
- [Rust source](https://github.com/argon-chat/skathi/blob/master/crates/sk-app/src/stdlib/collections.rs)

## Syntax

```ts
import { DisjointSet } from "skathi:collections";

export interface DisjointSet {
    readonly size: number;
    /** The number of separate sets. */
    readonly count: number;
    /** The element that stands for `element`'s set. It changes as sets merge. */
    find(element: number): number;
    /** Merges the two sets; `false` when they already were one. */
    union(a: number, b: number): boolean;
    connected(a: number, b: number): boolean;
}
new DisjointSet(size: number): DisjointSet
```

| Parameter | Type | Description |
| --- | --- | --- |
| `size` | `number` | The number of elements. They are the integers from 0 up to, not including, `size`. |

## Behavior

- `new DisjointSet(size)` starts with every element on its own. Use it for grouping, flood fill and connected components.
- `union(a, b)` merges the sets of the two elements. It returns `true` when they were separate and `false` when they already were one.
- `connected(a, b)` says whether the two elements are in one set.
- `find(element)` names the element that stands for the set of `element`. It changes as sets merge, so compare two `find()` results; do not store one.
- `count` is the number of separate sets left. `size` is the number of elements.
- The elements are fixed, so unlike the other classes of the module it has no `clear()`. It is not iterable.
- It uses union by rank and shortens the paths on `find()`. The host keeps the contents.

## Examples

### Merge and ask

```ts
import { DisjointSet } from "skathi:collections";

const sets = new DisjointSet(6);
sets.union(0, 1); // true
sets.union(1, 2); // true
sets.union(0, 2); // false

sets.count; // 4
sets.connected(0, 2); // true
sets.connected(0, 5); // false
sets.find(2) === sets.find(0); // true
```

### Count the islands of a grid

```ts
import { DisjointSet } from "skathi:collections";

export function countIslands(land: readonly boolean[], width: number): number {
  const sets = new DisjointSet(land.length);
  let water = 0;
  for (let i = 0; i < land.length; i++) {
    if (!land[i]) {
      water++;
      continue;
    }
    if (i % width !== 0 && land[i - 1]) sets.union(i, i - 1);
    if (i >= width && land[i - width]) sets.union(i, i - width);
  }
  return sets.count - water;
}
```

## Edge cases

- `find()`, `union()` and `connected()` throw a `RangeError` for an element outside `0..size` or one that is not a non-negative integer.
- The constructor throws a `RangeError` when the size is not a non-negative integer or is 2^32 or more.

## Related

- [BitSet](bit-set.md)
- [IntervalTree](interval-tree.md)
