# BitSet

> A fixed number of flags, stored 64 to a word, with set operations.

Source: https://skathi.land/std/bit-set/

- Kind: Class (skathi:collections)
- Status in Skathi: Supported since 0.7.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. A browser has no such module, and an import of it fails there.

## Syntax

```ts
import { BitSet } from "skathi:collections";

new BitSet(size: number)

readonly bits.size: number
bits.set(index: number): this
bits.clear(index?: number): void
bits.has(index: number): boolean
bits.count(): number
bits.and(other: BitSet): BitSet
bits.or(other: BitSet): BitSet
bits.xor(other: BitSet): BitSet
bits.andNot(other: BitSet): BitSet
bits.indices(): Uint32Array
bits[Symbol.iterator](): Iterator<number>
```

| Parameter | Type | Description |
| --- | --- | --- |
| `size` | `number` | The number of flags the set holds. An integer from 0 to 2^32. |

## Behavior

- `new BitSet(size)` holds `size` flags, all off. The size is fixed. Use it for millions of flags and for set operations.
- The host keeps the contents.
- `size` is the number of bits the set holds, set or not. `count()` is the number of bits that are on.
- `set(index)` turns one flag on and returns the set, so calls chain. `clear(index)` turns one flag off, and `clear()` without an index clears them all.
- `and()`, `or()`, `xor()` and `andNot()` return a new set and leave both operands as they were. `andNot(other)` gives the bits of this set that `other` does not have.
- `indices()` returns the indices that are on, in order, as a `Uint32Array` in one call. Iterating the set gives the same indices. Both are a copy taken at the time of the call.

## Examples

### Set, test and combine

```ts
import { BitSet } from "skathi:collections";

const even = new BitSet(130);
const low = new BitSet(130);
for (let i = 0; i < 130; i += 2) even.set(i);
for (let i = 0; i < 6; i++) low.set(i);

even.size; // 130
even.count(); // 65
even.has(4); // true
even.has(5); // false
even.has(1_000); // false

[...even.and(low)]; // [0, 2, 4]
low.or(new BitSet(130).set(64)).indices(); // Uint32Array [0, 1, 2, 3, 4, 5, 64]
```

### Track which rows of a large table are selected

```ts
import { BitSet } from "skathi:collections";

export class Selection {
  #rows: BitSet;

  constructor(rowCount: number) {
    this.#rows = new BitSet(rowCount);
  }

  toggle(row: number): void {
    if (this.#rows.has(row)) this.#rows.clear(row);
    else this.#rows.set(row);
  }

  get count(): number {
    return this.#rows.count();
  }

  visible(filtered: BitSet): Uint32Array {
    return this.#rows.and(filtered).indices();
  }
}
```

## Edge cases

- `set()` and `clear(index)` throw a `RangeError` for an index outside the set or one that is not a non-negative integer. `has()` answers `false` instead.
- `and()`, `or()`, `xor()` and `andNot()` throw a `RangeError` when the two sets are not the same size, and a `TypeError` when the argument is not a `BitSet`.
- The constructor throws a `RangeError` when the size is not a non-negative integer or is above 2^32 bits.

## Related

- [BloomFilter](bloom-filter.md)
- [DisjointSet](disjoint-set.md)
- [RingBuffer](ring-buffer.md)
