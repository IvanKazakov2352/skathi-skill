# Glob

> A path pattern such as src/**/*.ts, matched against strings.

Source: https://skathi.land/std/glob/

- Kind: Class (skathi:text)
- Status in Skathi: Supported since 0.7.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. A browser has no such module, and an import of it fails there.
- In workers: A worker can import it. [Workers](../guides/workers.md)
- [Rust source](https://github.com/argon-chat/skathi/blob/master/crates/sk-app/src/stdlib/text.rs)

## Syntax

```ts
import { Glob } from "skathi:text";

new Glob(pattern: string, options?: { caseSensitive?: boolean })

glob.match(path: string): boolean
glob.filter(paths: readonly string[]): string[]
```

| Parameter | Type | Description |
| --- | --- | --- |
| `pattern` | `string` | The pattern, in the syntax below. |
| `options.caseSensitive` | `boolean` | `true` by default. `false` compares without regard to case. |

## Behavior

- The syntax is the one `Bun.Glob` and shell globs use. The whole path must match, not a part of it.
- `match()` only compares strings: it does not read a folder. To list files, get the paths first and pass them to `filter()`, which checks them all in one call.
- The separator is `/`. On Windows a `\` in the path counts as `/`, so paths from the system match the same patterns.
- A name that starts with a dot is matched like any other: `*` matches `.env`.
- An unclosed `[` or `{` is an ordinary character.

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `*` | Supported | 0.7.0 | Any characters except `/`, or none. |
| `**` | Supported | 0.7.0 | As a whole path segment: any number of segments, or none. `src/**/*.ts` matches `src/a.ts` and `src/x/y/a.ts`. Inside a segment (`a**b`) it is `*`. |
| `?` | Supported | 0.7.0 | One character except `/`. |
| `[abc] [a-z] [!a-z]` | Supported | 0.7.0 | One character of a set or a range; `!` or `^` first negates it. It never matches `/`. |
| `{a,b}` | Supported | 0.7.0 | Either alternative; they nest. At most 1024 patterns after expansion. |
| `\` | Supported | 0.7.0 | Takes the next character literally: `\*` is a star. |
| `!pattern` | Supported | 0.7.0 | A leading `!` negates the whole pattern. |

## Examples

### Pick the files a rule applies to

```ts
import { Glob } from "skathi:text";

const sources = new Glob("src/**/*.{ts,vue}");
sources.match("src/components/App.vue"); // true
sources.match("src/main.ts"); // true
sources.match("docs/main.ts"); // false

const notDocs = new Glob("!**/*.md");
notDocs.filter(["README.md", "src/a.ts", "docs/b.md"]); // ["src/a.ts"]
```

## Edge cases

- `TypeError`: the pattern or a path is not a string, or `paths` is not an array.
- `RangeError`: the braces expand to more than 1024 patterns.

## Types

### GlobOptions

```ts
export interface GlobOptions {
    /** `true` by default. */
    caseSensitive?: boolean;
}
```

## Related

- [TextSearch](text-search.md)
