# BloomFilter

> A set that answers "certainly not" or "probably": it never misses a value it was given.

Source: https://skathi.land/std/bloom-filter/

- Kind: Class (skathi:collections)
- Status in Skathi: Supported since 0.7.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. A browser has no such module, and an import of it fails there.
- In workers: A worker can import it. [Workers](../guides/workers.md)
- [Rust source](https://github.com/argon-chat/skathi/blob/master/crates/sk-app/src/stdlib/collections.rs)

## Syntax

```ts
import { BloomFilter, type BloomKey } from "skathi:collections";

export interface BloomFilter<T extends BloomKey = BloomKey> {
    /** Values added, counting repeats. */
    readonly size: number;
    /** The bits the filter was sized to. */
    readonly bits: number;
    add(value: T): this;
    addAll(values: readonly T[]): this;
    /** `false`: the value was never added. `true`: it was, or this is a false positive. */
    mightHave(value: T): boolean;
    clear(): void;
}
new BloomFilter<T extends BloomKey = BloomKey>(expected: number, falsePositiveRate?: number): BloomFilter<T>

export type BloomKey = string | number | bigint | BufferSource;
```

| Parameter | Type | Description |
| --- | --- | --- |
| `expected` | `number` | The number of values the filter is sized for. From 1 to 10^10. |
| `falsePositiveRate` (optional) | `number` | The share of wrong `true` answers to size for, above 0 and below 1. Default: `0.01`. |

## Behavior

- The filter holds a fingerprint of the values added, not the values. Use it to answer "certainly not seen" before a costly check.
- `mightHave(value)` is `false` only for a value that was never added. `true` means it was added or, at about the rate asked for, that it collides with values that were.
- `add(value)` and `addAll(values)` take strings, numbers, bigints and bytes (an `ArrayBuffer` or a view of one). Both return the filter, so calls chain.
- A string and a number that print the same are different values: after `add(42)`, `mightHave("42")` is not made `true` by it.
- `size` counts the values added, counting repeats. `bits` is the memory the filter was sized to, in bits. `clear()` empties the filter and sets `size` to 0.
- A value cannot be removed, and the values cannot be listed. Adding more than `expected` values raises the rate of false positives.
- The host keeps the contents.

## Examples

### Add and ask

```ts
import { BloomFilter } from "skathi:collections";

const seen = new BloomFilter<string | number>(100);
seen.add("alpha").addAll(["beta", 42]);

seen.mightHave("alpha"); // true
seen.mightHave(42); // true
seen.mightHave("gamma"); // false
seen.mightHave("42"); // false
seen.size; // 3
```

### Skip a disk lookup for keys that were never stored

```ts
import { BloomFilter } from "skathi:collections";

const stored = new BloomFilter<string>(1_000_000, 0.001);

export function remember(key: string): void {
  stored.add(key);
}

export async function load(key: string, read: (key: string) => Promise<Uint8Array | null>): Promise<Uint8Array | null> {
  if (!stored.mightHave(key)) return null;
  return read(key);
}
```

## Edge cases

- `add()`, `addAll()` and `mightHave()` throw a `TypeError` for a value that is not a string, a number, a bigint or bytes.
- `addAll()` throws a `TypeError` when its argument is not an array.
- The constructor throws a `RangeError` when `expected` is not from 1 to 10^10, or the rate is not between 0 and 1.
- The constructor throws a `RangeError` when that many values at that rate need more than 4 GiB.

## Related

- [BitSet](bit-set.md)
- [Trie](trie.md)
