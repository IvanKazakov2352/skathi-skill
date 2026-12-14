# Patch

> A unified diff as git writes and reads it: parsed from git's output or made from two texts, applied, cut down to some hunks or lines, and reversed.

Source: https://skathi.land/std/patch/

- Kind: Class (skathi:text)
- Status in Skathi: Supported since 0.7.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. A browser has no such module, and an import of it fails there.
- In workers: A worker can import it. [Workers](../guides/workers.md)
- [Rust source](https://github.com/argon-chat/skathi/blob/master/crates/sk-app/src/stdlib/text.rs)

## Syntax

```ts
import { Patch } from "skathi:text";

Patch.parse(text: string): Patch
Patch.from(oldText: DiffSource, newText: DiffSource, options?: DiffOptions & {
  oldName?: string
  newName?: string
}): Patch

readonly patch.files: PatchFile[]
patch.apply(text: string, options?: { file?: number; fuzz?: number; reverse?: boolean }): {
  text: string
  rejected: number[]
}
patch.select(
  picks: { file: number; hunks?: number[]; lines?: [hunk: number, line: number][] }[],
  options?: { reverse?: boolean },
): Patch
patch.reverse(): Patch
patch.toString(): string

interface PatchFile {
  oldPath: string | null; newPath: string | null   // null for /dev/null
  status: "modified" | "added" | "deleted" | "renamed" | "copied"
  oldMode?: number; newMode?: number               // 0o100644, 0o100755, ...
  binary: boolean
  hunks: DiffHunk[]                                // with section and noNewline where the patch has them
}
```

| Parameter | Type | Description |
| --- | --- | --- |
| `text` | `string` | For `parse()`: the output of `git diff`, `git show`, `git format-patch` or `diff -u`. Text around the diffs, such as a commit message, is skipped. |
| `options` | `DiffOptions` | For `from()`: the options of [`TextDiff`](text-diff.md), and `oldName` and `newName` for the `---` and `+++` lines. |
| `options.file` | `number` | For `apply()`: which file of the patch. 0 by default. |
| `options.fuzz` | `number` | For `apply()`: how many context lines a hunk may drop at each end to find its place. 0 by default, as `git apply`. |
| `options.reverse` | `boolean` | For `apply()`: undo the patch instead. |
| `picks` | `object[]` | For `select()`: per file, the hunks to take whole and single lines as `[hunk, line]`, indices into `files[file].hunks[hunk].lines`. A file given without either is taken whole. |
| `options.reverse` | `boolean` | For `select()`: the patch that takes the picked lines back out of the new side, with the lines still picked by their indices in this patch. |

## Behavior

- `parse()` reads git's extended headers: new and deleted files, renames and copies with their similarity, mode changes, the `index` line, quoted paths with unusual characters, `Binary files … differ` and `GIT binary patch`, and `\ No newline at end of file`. Paths come without git's `a/` and `b/`. `toString()` writes the same form back, so a patch read from git and cut down goes back to git.
- `select()` is how a git client stages one hunk or a few lines: an unpicked deleted line stays as context, an unpicked added line is left out, and the line numbers of the hunks after it are counted again. Pass the result's `toString()` to `git apply --cached` on its standard input.
- `apply()` applies one file's hunks to a text, in order. A hunk goes where its line numbers say when its lines are there; otherwise it is looked for further away in both directions, so a file that changed above it still takes it. A hunk whose context stops at the start or the end of the file stays there, as in git. A hunk that finds no place is skipped and its index is in `rejected`; the others are still applied.
- `select(picks, { reverse: true })` is how a git client unstages or discards a few lines: the result applies to the new side (the index for `git diff --cached`, the work tree for `git diff`) and leaves every other line as it is there. An unpicked added line stays as context and an unpicked deleted line is left out, as `git checkout -p` does. Pass its `toString()` to `git apply --cached` or `git apply`.
- `reverse()` swaps the old and new sides: paths, modes, added and deleted, the `index` hashes, and the lines of every hunk. Within a run of changes the deleted lines come first, as git writes them, so a line can have another index in the reversed patch than in this one. Pick lines from the patch the user sees and pass `reverse: true` to `select()` rather than picking from `reverse()`.
- `files` is made on first read and kept; the patch itself does not change, and `select()` and `reverse()` return new patches.
- Only text is applied: a binary file's part is kept in `toString()` but `apply()` refuses it.

## Examples

### Stage three lines of a file

```ts
import { Process } from "skathi:process";
import { Patch } from "skathi:text";

const { stdout } = await Process.exec("git", ["diff", "--", "src/app.ts"]);
const patch = Patch.parse(stdout);

// Lines 4 to 6 of the first hunk, as the user selected them.
const staged = patch.select([{ file: 0, lines: [[0, 4], [0, 5], [0, 6]] }]);

const git = Process.spawn("git", ["apply", "--cached", "-"]);
const input = git.stdin!.getWriter();
await input.write(new TextEncoder().encode(staged.toString()));
await input.close();
await git.exited;
```

### Discard two lines from the work tree

```ts
import { Process } from "skathi:process";
import { Patch } from "skathi:text";

const { stdout } = await Process.exec("git", ["diff", "--", "src/app.ts"]);
const patch = Patch.parse(stdout);

// The same indices the view showed; the result applies to the work tree.
const discard = patch.select([{ file: 0, lines: [[0, 4], [0, 5]] }], { reverse: true });

const git = Process.spawn("git", ["apply", "-"]);
const input = git.stdin!.getWriter();
await input.write(new TextEncoder().encode(discard.toString()));
await input.close();
await git.exited;
```

### Show a commit

```ts
import { Patch } from "skathi:text";

for (const file of Patch.parse(show).files) {
  console.log(file.status, file.newPath ?? file.oldPath, file.binary ? "(binary)" : `${file.hunks.length} hunks`);
}
```

### Apply a patch to a text, and undo it

```ts
import { Patch } from "skathi:text";

const patch = Patch.from(draft, edited, { oldName: "a/notes.md", newName: "b/notes.md" });
const { text, rejected } = patch.apply(otherCopyOfDraft);
if (rejected.length) console.warn(`${rejected.length} hunks did not fit`);

const undone = patch.apply(edited, { reverse: true }).text; // draft again
```

## Edge cases

- `SyntaxError`: `parse()` meets a hunk whose header is malformed or whose lines do not match its counts; the message names the line.
- `TypeError`: `new Patch()`; a text is not a string; `apply()` on a binary file; a pick is not an object or a line is not `[hunk, line]`.
- `RangeError`: a file, hunk or line index that the patch does not have, or a negative or fractional `fuzz`.

## Types

### DiffSource

A text to compare: a string, or bytes read as UTF-8.

```ts
export type DiffSource = string | Uint8Array | NativeBuffer;
```

### PatchApplyOptions

```ts
export interface PatchApplyOptions {
    /** Which file of the patch, 0 by default. */
    file?: number;
    /** Context lines a hunk may drop at each end to find its place, 0 by default. */
    fuzz?: number;
    reverse?: boolean;
}
```

### PatchPick

```ts
export interface PatchPick {
    file: number;
    /** Whole hunks, by index. */
    hunks?: number[];
    /** Single lines as `[hunk, line]`, indices into `files[file].hunks[hunk].lines`. */
    lines?: [
        number,
        number
    ][];
}
```

### PatchResult

```ts
export interface PatchResult {
    text: string;
    /** The hunks that found no place, by index; the others are applied. */
    rejected: number[];
}
```

### PatchSelectOptions

```ts
export interface PatchSelectOptions {
    /** The patch that takes the picked lines back out of the new side, as `git apply` takes it. */
    reverse?: boolean;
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

- [TextDiff](text-diff.md)
