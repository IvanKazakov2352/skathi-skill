# FileList

> The list of files chosen in a file input or dropped on an element.

Source: https://skathi.land/web-platform/file-list/

- Kind: Interface (Streams, binary data and encoding)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- MDN: https://developer.mozilla.org/docs/Web/API/FileList
- [Rust source](https://github.com/argon-chat/redjs/blob/master/redjs/src/webapi/file.rs)

## Syntax

```ts
interface FileList extends Iterable<File> {
    readonly length: number;
    item(index: number): File | null;
    readonly [index: number]: File;
}
new FileList(): FileList
```

## Examples

### Import several CSV files at once

```vue
<script setup lang="ts">
import { ref } from "vue";

const imported = ref<string[]>([]);

async function onPick(e: Event) {
  const files = (e.target as HTMLInputElement).files!;
  for (const file of files) {
    const text = await file.text();
    imported.value.push(file.name + ": " + text.split("\n").length + " lines");
  }
}
</script>

<template>
  <input type="file" accept=".csv" multiple @change="onPick" />
  <ul><li v-for="line in imported" :key="line">{{ line }}</li></ul>
</template>
```

## Edge cases

- A cancelled picker fires `cancel` and keeps the previous `files`.
- Setting `input.value = ""` clears `files`; any other value throws `InvalidStateError`.
- `input.value` reads `C:\fakepath\` followed by the first file's name, on every platform.
- Assigning `input.files` anything but a `FileList` throws a `TypeError`, and assigning one fires no event.
- `dataTransfer.files` is empty during `dragenter` and `dragover`; the files are readable in `drop`.

## Related

- [File](file.md)
- [<input type=file>](input-type-file.md)
