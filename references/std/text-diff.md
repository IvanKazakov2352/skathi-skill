# TextDiff

> The changes that turn one text into another, by lines, words or characters, and a three-way merge with conflict markers.

Source: https://skathi.land/std/text-diff/

- Kind: Namespace (skathi:text)
- Status in Skathi: Supported since 0.7.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. A browser has no such module, and an import of it fails there.
- In workers: A worker can import it. [Workers](../guides/workers.md)

## Syntax

```ts
import { TextDiff } from "skathi:text";

type DiffSource = string | Uint8Array | NativeBuffer   // bytes are read as UTF-8

TextDiff.changes(oldText: DiffSource, newText: DiffSource, options?: DiffOptions): DiffChange[]
TextDiff.changesAsync(oldText: DiffSource, newText: DiffSource, options?: DiffOptions): Promise<DiffChange[]>
TextDiff.lines(oldText: DiffSource, newText: DiffSource, options?: DiffOptions): DiffHunk[]
TextDiff.words(oldText: string, newText: string, options?: DiffOptions): DiffOp[]
TextDiff.chars(oldText: string, newText: string, options?: DiffOptions): DiffOp[]
TextDiff.unified(oldText: DiffSource, newText: DiffSource, options?: DiffOptions & {
  oldName?: string
  newName?: string
}): string
TextDiff.merge(base: string, ours: string, theirs: string, options?: {
  style?: "merge" | "diff3" | "zdiff3"
  labels?: [base: string, ours: string, theirs: string]
}): { text: string; conflicts: MergeConflict[] }

interface DiffOptions {
  algorithm?: "histogram" | "myers" | "patience"
  ignoreWhitespace?: "none" | "trailing" | "amount" | "all"
  ignoreCase?: boolean
  ignoreLineEndings?: boolean
  context?: number
  inline?: "none" | "words" | "chars"
}
interface DiffChange {
  oldStart: number; oldEnd: number      // lines from 0, the end not included
  newStart: number; newEnd: number
  inline?: { oldFrom: number; oldTo: number; newFrom: number; newTo: number }[]
}
interface DiffOp { op: "equal" | "delete" | "insert"; text: string }
interface DiffHunk {
  oldStart: number; oldLines: number    // line numbers start at 1
  newStart: number; newLines: number
  lines: DiffOp[]                       // one per line, without its "\n"
}
interface MergeConflict {
  base: [number, number]; ours: [number, number]; theirs: [number, number]
  at: number                            // the line of "<<<<<<<" in text
}
```

| Parameter | Type | Description |
| --- | --- | --- |
| `oldText` | `DiffSource` | The text before the change. |
| `newText` | `DiffSource` | The text after it. |
| `options.algorithm` | `string` | `"histogram"` by default: on code it gives the hunks a person would write and does not pair up unrelated closing braces. `"myers"` gives the fewest deletions and insertions; `chars()` uses it by default. `"patience"` anchors on lines that occur once on each side. |
| `options.ignoreWhitespace` | `string` | `"trailing"` ignores spaces at the end of a line, `"amount"` also treats any run of spaces as one, `"all"` ignores every space and tab. Like `git diff` with `--ignore-space-at-eol`, `-b` and `-w`. |
| `options.ignoreCase` | `boolean` | Compare without regard to case, for any script. |
| `options.ignoreLineEndings` | `boolean` | Treat `\r\n` and `\n` as the same line ending. |
| `options.context` | `number` | For `lines()`, `unified()` and patches: unchanged lines kept around a change. 3 by default. |
| `options.inline` | `string` | For `changes()`: `"words"` or `"chars"` also compares the replaced lines inside, for the highlight GitHub and editors show within a line. |
| `options.oldName, options.newName` | `string` | For `unified()`: with both, the text starts with the `---` and `+++` lines. |
| `options.style` | `string` | For `merge()`: `"merge"` shows both sides in a conflict, `"diff3"` adds the base lines between them, `"zdiff3"` does too and moves lines both sides share out of the conflict, as `"merge"` does. |
| `options.labels` | `[string, string, string]` | For `merge()`: the names after the markers, in the order of the arguments: base, ours, theirs. `["base", "ours", "theirs"]` by default. |

## Behavior

- `changes()` is the call for large files: it returns four numbers per change and copies no text into JS. Slice the lines yourself, or show them from the text you already have. Equal texts give `[]`.
- `changesAsync()` does the same on a worker thread and answers with a promise, so a diff of tens of thousands of lines does not hold a frame.
- `inline` offsets are in UTF-16 code units from the start of each whole text, so `oldText.slice(oldFrom, oldTo)` is the changed part. A change that only adds or only removes lines has an empty `inline`, and so does one longer than 16 384 code units on a side (4096 for `chars`).
- `lines()` returns hunks: each is a group of changed lines with `context` unchanged lines around them, and two changes closer than that share a hunk.
- `words()` compares runs of letters and digits (and `_`), runs of spaces, line breaks and every other character on its own; an emoji with its modifiers or joiners stays one piece. `chars()` compares characters. In both, joining the `equal` and `insert` runs gives the new text and joining `equal` and `delete` gives the old one.
- `unified()` returns the line changes as `diff -u` prints them. Equal texts give `""`. For a patch you go on to apply, cut down or reverse, use [`Patch.from()`](patch.md).
- Bytes are read as UTF-8 in the host, without making a string in JS first: a file read into a `NativeBuffer` is compared as it is. Bytes that are not UTF-8 count as U+FFFD.
- A line is what ends with `\n`; a `\r` before it is part of the line unless `ignoreLineEndings` is set. A last line without `\n` differs from the same line with it, and `unified()` marks it with `\ No newline at end of file`.
- `merge()` applies the changes from `base` to `ours` and from `base` to `theirs`. Changes to different lines merge; changes that overlap or touch conflict unless both sides made the same one, as in git. `conflicts` gives each conflict's lines in the three inputs and where its `<<<<<<<` line is in `text`, so a conflict screen does not have to parse the markers. Markers end in `\r\n` when the texts do.
- Changes are moved to the latest place where they still fit, as git does, so a block of added lines ends before the line that follows it rather than in the middle of a repeated one.
- The time grows with the size of the texts and the number of differences. Two versions of a 50 000-line file with changes all over it compare in tens of milliseconds; two unrelated texts are fast with `histogram` and slow with `myers`.

## Examples

### Highlight what changed in a file

```ts
import { TextDiff } from "skathi:text";

const changes = await TextDiff.changesAsync(saved, edited, { inline: "words" });
for (const change of changes) {
  markLines("removed", change.oldStart, change.oldEnd);
  markLines("added", change.newStart, change.newEnd);
  for (const part of change.inline ?? []) {
    markRange("removed", part.oldFrom, part.oldTo); // offsets into saved
    markRange("added", part.newFrom, part.newTo); // offsets into edited
  }
}
```

### Compare two files without strings

```ts
import { TextDiff } from "skathi:text";

// Bytes as a Uint8Array or a NativeBuffer, read as UTF-8 in the host.
const changes = TextDiff.changes(before, after, { ignoreWhitespace: "amount" });
```

### The edit inside one line

```ts
import { TextDiff } from "skathi:text";

TextDiff.words("let total = a + b;", "let sum = a + b;");
// [
//   { op: "equal", text: "let " },
//   { op: "delete", text: "total" },
//   { op: "insert", text: "sum" },
//   { op: "equal", text: " = a + b;" },
// ]
```

### Merge two edits of one text

```ts
import { TextDiff } from "skathi:text";

const { text, conflicts } = TextDiff.merge(base, mine, theirs, { style: "zdiff3" });
if (conflicts.length) {
  for (const c of conflicts) console.log(`conflict at line ${c.at + 1}`);
} else {
  save(text);
}
```

## Edge cases

- `TypeError`: a text is not a string or bytes (`words()`, `chars()` and `merge()` take strings only), an option is not one of its values, only one of `oldName` and `newName` is given, or `labels` is not three strings without line breaks.
- `RangeError`: `context` is not a non-negative integer.
- `changesAsync()` rejects with the same errors instead of throwing.

## Types

### DiffOptions

```ts
export interface DiffOptions {
    /** `"histogram"` by default; `chars()` uses `"myers"`. */
    algorithm?: "histogram" | "myers" | "patience";
    ignoreWhitespace?: "none" | "trailing" | "amount" | "all";
    ignoreCase?: boolean;
    /** `\r\n` and `\n` are the same line ending. */
    ignoreLineEndings?: boolean;
    /** Unchanged lines kept around a change, 3 by default. */
    context?: number;
    /** For `changes()`: the parts that differ inside replaced lines, by words or by characters. */
    inline?: "none" | "words" | "chars";
}
```

### DiffSource

A text to compare: a string, or bytes read as UTF-8.

```ts
export type DiffSource = string | Uint8Array | NativeBuffer;
```

### InlineChange

Offsets in UTF-16 code units from the start of each text.

```ts
export interface InlineChange {
    oldFrom: number;
    oldTo: number;
    newFrom: number;
    newTo: number;
}
```

### MergeOptions

```ts
export interface MergeOptions {
    /** `"merge"` by default; `"diff3"` and `"zdiff3"` also show the base lines. */
    style?: "merge" | "diff3" | "zdiff3";
    /** The names after the markers, in argument order: base, ours, theirs. */
    labels?: [
        string,
        string,
        string
    ];
}
```

### MergeResult

```ts
export interface MergeResult {
    /** With conflict markers where there are conflicts. */
    text: string;
    conflicts: MergeConflict[];
}
```

### UnifiedDiffOptions

```ts
export interface UnifiedDiffOptions extends DiffOptions {
    /** With both names the text starts with the `---` and `+++` lines. */
    oldName?: string;
    newName?: string;
}
```

## Related

- [Patch](patch.md)
- [TextSearch](text-search.md)
- [StringReader](string-reader.md)
