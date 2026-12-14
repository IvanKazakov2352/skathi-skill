# IntervalTree

> Keeps values on closed intervals of numbers and finds the ones that cover a point or meet a range.

Source: https://skathi.land/std/interval-tree/

- Kind: Class (skathi:collections)
- Status in Skathi: Supported since 0.7.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. A browser has no such module, and an import of it fails there.
- In workers: A worker can import it. [Workers](../guides/workers.md)
- [Rust source](https://github.com/argon-chat/skathi/blob/master/crates/sk-app/src/stdlib/collections.rs)

## Syntax

```ts
import { IntervalTree } from "skathi:collections";

export interface IntervalTree<V> {
    readonly size: number;
    insert(lo: number, hi: number, value: V): this;
    /** The values whose interval shares at least a point with `lo..hi`, by the start of their interval. */
    overlapping(lo: number, hi: number): V[];
    containing(point: number): V[];
    /** Removes one interval with these ends and this value; `false` when there is none. */
    delete(lo: number, hi: number, value: V): boolean;
    clear(): void;
}
new IntervalTree<V>(): IntervalTree<V>
```

## Behavior

- Use it for timelines, ranges of text and schedules.
- The intervals are closed: `lo` and `hi` both belong to the interval. Two intervals that only touch at an end overlap.
- `insert(lo, hi, value)` adds one entry and returns the tree. The same interval can hold several values, and the same value can be inserted more than once.
- `overlapping(lo, hi)` returns the values whose interval shares at least a point with the range, ordered by the start of their interval. Entries with the same start come in the order they were inserted.
- `containing(point)` returns the values whose interval covers the point, in the same order.
- `delete(lo, hi, value)` removes one entry with those ends and that value, compared as `Object.is()` does. It returns `false` when there is none.
- `size` is the number of entries. The tree is not iterable.
- An insert or a delete moves the entries after it, so its cost grows with the size of the tree. The first query after a change rebuilds the search index; the queries after that are fast.
- The host keeps the intervals. The values stay JS values and can be of any kind.

## Examples

### Find the clips under the playhead

```ts
import { IntervalTree } from "skathi:collections";

interface Clip {
  name: string;
}

const intro: Clip = { name: "intro" };
const scene: Clip = { name: "scene" };

const clips = new IntervalTree<Clip>();
clips.insert(0, 4.5, intro).insert(4, 12, scene);

clips.containing(4.2); // [intro, scene]
clips.containing(8); // [scene]
```

### Overlap, delete and identity

```ts
import { IntervalTree } from "skathi:collections";

const tree = new IntervalTree<string>();
tree.insert(0, 10, "a").insert(5, 15, "b").insert(20, 30, "c").insert(5, 15, "b2");

tree.overlapping(8, 20); // ["a", "b", "b2", "c"]
tree.delete(5, 15, "b"); // true
tree.delete(5, 15, "b"); // false
tree.containing(12); // ["b2"]
tree.size; // 3
tree.overlapping(16, 19); // []

const marker = { id: 9 };
const objects = new IntervalTree<object>();
objects.insert(1, 2, marker);
objects.delete(1, 2, { id: 9 }); // false
objects.delete(1, 2, marker); // true
```

## Edge cases

- `insert()`, `overlapping()` and `delete()` throw a `RangeError` when `lo` is above `hi` or either is `NaN`.
- `delete()` needs the same ends and the same value. An object equal in content but not the same object does not match.

## Limitations

- `Deque`, `PriorityQueue`, the sorted and ordered maps, `LRUCache` and the other containers of arbitrary values are not in this module yet.

## Related

- [Trie](trie.md)
- [DisjointSet](disjoint-set.md)
