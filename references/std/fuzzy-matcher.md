# FuzzyMatcher

> Rank command names, paths or other labels and highlight the characters that matched.

Source: https://skathi.land/std/fuzzy-matcher/

- Kind: Namespace (skathi:text)
- Status in Skathi: Supported since 0.10.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. A browser has no such module, and an import of it fails there.
- In workers: A worker can import it. [Workers](../guides/workers.md)

## Syntax

```ts
import { FuzzyMatcher, type FuzzyMatch } from "skathi:text";

FuzzyMatcher.rank(query: string, candidates: readonly string[], options?: { limit?: number }): FuzzyMatch[]
```

## Behavior

- The query's characters must occur in order. Comparison uses the same one-character lowercase mapping as `TextSearch`. An exact label ranks first, followed by contiguous matches. For a subsequence, consecutive characters and word initials score higher, and gaps reduce the score.
- Each result has the candidate's original `index`, its `score` and its highlight `ranges`. Each range groups consecutive matches as `{ index, length }` in UTF-16 code units. Use it directly with `String.slice()`.
- Results are ordered by descending score. Ties keep the input order. An empty query returns the candidates in order with score 0 and empty ranges. The optional non-negative integer `limit` caps the number of results.

## Examples

### Highlight a branch name

```ts
import { FuzzyMatcher } from "skathi:text";

const branches = ["fix/audio-output", "feature/branch-menu", "main"];
for (const { index, ranges } of FuzzyMatcher.rank("brm", branches, { limit: 8 })) {
  const label = branches[index]!;
  const highlights = ranges.map(r => label.slice(r.index, r.index + r.length));
  console.log(label, highlights); // feature/branch-menu, ["br", "m"]
}
```

## Types

### FuzzyMatch

```ts
export interface FuzzyMatch {
    /** Position in the input list. */
    index: number;
    /** Higher scores are better matches for the same query. */
    score: number;
    /** Consecutive matched characters grouped in UTF-16 code units. */
    ranges: {
        index: number;
        length: number;
    }[];
}
```

## Related

- [TextSearch](text-search.md)
- [Glob](glob.md)
