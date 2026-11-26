# Trie

> Maps string keys to values, keeps the keys in order and searches them by prefix.

Source: https://skathi.land/std/trie/

- Kind: Class (skathi:collections)
- Status in Skathi: Supported since 0.7.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. A browser has no such module, and an import of it fails there.

## Syntax

```ts
import { Trie } from "skathi:collections";

new Trie<V>()

readonly trie.size: number
trie.set(key: string, value: V): this
trie.get(key: string): V | undefined
trie.has(key: string): boolean
trie.delete(key: string): boolean
trie.withPrefix(prefix: string): IterableIterator<[string, V]>
trie.longestPrefix(text: string): string | undefined
trie.clear(): void
trie[Symbol.iterator](): Iterator<[string, V]>
```

## Behavior

- Use it for search by prefix, autocomplete and routes.
- `set()`, `get()`, `has()` and `delete()` work as on a `Map`. `set()` on a key that is there replaces its value. `delete()` says whether the key was there.
- `withPrefix(prefix)` iterates the `[key, value]` entries whose key starts with `prefix`, in key order. A key equal to the prefix is one of them.
- `longestPrefix(text)` is the longest key that `text` starts with, or `undefined` when no key is a prefix of it.
- Iterating the trie gives every entry as `[key, value]`, in key order.
- Keys come in the order of their code points, not in the order they were set.
- `withPrefix()` and iteration go over the entries as they were when the call was made. A change made during the loop does not show in it.
- The host keeps the keys. The values stay JS values and can be of any kind.

## Examples

### Complete a command by its prefix

```ts
import { Trie } from "skathi:collections";

type Command = () => void;

const commands = new Trie<Command>();
commands.set("open file", () => console.log("file")).set("open folder", () => console.log("folder"));
commands.set("close tab", () => console.log("close"));

export function complete(typed: string): string[] {
  return [...commands.withPrefix(typed)].map(([name]) => name);
}

complete("open"); // ["open file", "open folder"]
```

### Find the route a path belongs to

```ts
import { Trie } from "skathi:collections";

const routes = new Trie<{ id: number }>();
routes.set("/", { id: 1 }).set("/users", { id: 2 }).set("/users/new", { id: 3 }).set("/about", { id: 4 });
routes.set("/about", { id: 5 });
routes.delete("/users/new"); // true
routes.delete("/nope"); // false
routes.set("/zeta", { id: 6 });

routes.size; // 4
[...routes].map(([key]) => key); // ["/", "/about", "/users", "/zeta"]
[...routes.withPrefix("/users")].map(([key, value]) => [key, value.id]); // [["/users", 2]]
routes.get("/about")?.id; // 5
routes.longestPrefix("/users/42"); // "/users"
routes.longestPrefix("nope"); // undefined
```

## Edge cases

- `set()`, `get()`, `has()`, `delete()`, `withPrefix()` and `longestPrefix()` throw a `TypeError` when the key, prefix or text is not a string. A number is not converted.
- `get()` returns `undefined` for a key that is not there, and also for a key whose value is `undefined`. Use `has()` to tell them apart.

## Limitations

- `Deque`, `PriorityQueue`, the sorted and ordered maps, `LRUCache` and the other containers of arbitrary values are not in this module yet.

## Related

- [IntervalTree](interval-tree.md)
- [BloomFilter](bloom-filter.md)
