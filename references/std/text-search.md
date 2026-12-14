# TextSearch

> Many fixed strings looked for in one pass over a text.

Source: https://skathi.land/std/text-search/

- Kind: Class (skathi:text)
- Status in Skathi: Supported since 0.7.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. A browser has no such module, and an import of it fails there.
- In workers: A worker can import it. [Workers](../guides/workers.md)
- [Rust source](https://github.com/argon-chat/skathi/blob/master/crates/sk-app/src/stdlib/text.rs)

## Syntax

```ts
import { TextSearch } from "skathi:text";

new TextSearch(patterns: readonly string[], options?: { ignoreCase?: boolean; wholeWord?: boolean })

search.findAll(text: string): { index: number; length: number; pattern: number }[]
search.test(text: string): boolean
```

| Parameter | Type | Description |
| --- | --- | --- |
| `patterns` | `string[]` | The strings to look for, taken literally. None may be empty. An empty list matches nothing. |
| `options.ignoreCase` | `boolean` | Compare without regard to case, for any script: `КОТ` finds `кот`. |
| `options.wholeWord` | `boolean` | Accept a match only when no letter, digit or `_` touches it on either side. |

## Behavior

- The patterns are compiled once into one automaton (Aho-Corasick), and a search reads the text once however many patterns there are. Make the search once and keep it. For a single pattern, or for a pattern with syntax, a `RegExp` is the tool.
- `findAll()` returns the matches from left to right. No match overlaps another. Of the patterns that match at the same place, the longest wins: with `["cat", "category"]` the text `category` is one match of the second pattern.
- `pattern` is the position of the pattern in the list given to the constructor.
- `index` and `length` are in UTF-16 code units, so `text.slice(m.index, m.index + m.length)` is the matched text.
- `ignoreCase` lowers each character on its own, without a locale. Characters whose lower case is more than one character (`İ`) are compared as they are, and `ß` does not match `ss`.

## Examples

### Highlight every mention

```ts
import { TextSearch } from "skathi:text";

const names = ["Ada", "Grace", "Linus"];
const mentions = new TextSearch(names, { ignoreCase: true, wholeWord: true });

for (const m of mentions.findAll(message)) {
  highlight(m.index, m.length, names[m.pattern]);
}
```

### A word filter

```ts
import { TextSearch } from "skathi:text";

const blocked = new TextSearch(blockedWords, { ignoreCase: true });
if (blocked.test(input.value)) showWarning();
```

## Edge cases

- `TypeError`: `patterns` is not an array, a pattern is not a string, or a pattern is empty.
- `TypeError`: the text is not a string.

## Types

### TextMatch

```ts
export interface TextMatch {
    /** In UTF-16 code units, as `String.prototype.indexOf` answers. */
    index: number;
    length: number;
    /** The position of the pattern in the list the search was made from. */
    pattern: number;
}
```

### TextSearchOptions

```ts
export interface TextSearchOptions {
    ignoreCase?: boolean;
    /** A match must not touch a letter, a digit or `_` on either side. */
    wholeWord?: boolean;
}
```

## Related

- [FuzzyMatcher](fuzzy-matcher.md)
- [Glob](glob.md)
- [TextDiff](text-diff.md)
