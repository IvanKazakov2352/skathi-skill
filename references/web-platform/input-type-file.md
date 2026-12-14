# <input type=file>

> A form control that lets the user choose files.

Source: https://skathi.land/web-platform/input-type-file/

- Kind: Element (Storage and files)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Editions: Desktop only. [Editions](../guides/editions.md)
- MDN: https://developer.mozilla.org/docs/Web/HTML/Reference/Elements/input/file

## Behavior

- Native pickers.

## Examples

### Import contacts from a CSV file

```vue
<script setup lang="ts">
import { ref } from "vue";

const rows = ref<string[][]>([]);

async function onPick(e: Event) {
  const file = (e.target as HTMLInputElement).files?.[0];
  if (!file) return;
  rows.value = (await file.text()).trim().split("\n").map((line) => line.split(","));
}
</script>

<template>
  <input type="file" accept=".csv,text/csv" @change="onPick" />
  <p>{{ rows.length }} contacts</p>
</template>
```

### Open the picker from your own button

`showPicker()` runs inside the button's click, which supplies the user gesture.

```vue
<script setup lang="ts">
import { ref } from "vue";

const emit = defineEmits<{ attach: [files: File[]] }>();
const input = ref<HTMLInputElement | null>(null);
</script>

<template>
  <button class="attach" @click="input!.showPicker()">Attach files</button>
  <input ref="input" class="hidden" type="file" multiple @change="emit('attach', Array.from(input!.files!))" />
</template>

<style scoped>
.hidden { display: none; }
</style>
```

## Edge cases

- `value` reads `C:\fakepath\` followed by the first file's name. Setting it to `""` clears the selection; any other value throws an `InvalidStateError`.
- A `click()` without a user gesture opens nothing and logs `File chooser dialog can only be shown with a user activation.`; `showPicker()` without one throws a `NotAllowedError`.
- A choice sets `files`, then fires `input` and `change`. Dismissing the picker, or choosing the same files again, fires `cancel` instead.
- A `<label for>` pointing at the input opens the same picker.
- The button and its status text copy Chromium's English strings (`Choose File`, `No file chosen`); restyle the button with `::file-selector-button`.

## Related

- [FileList](file-list.md)
- [<a download>](a-download.md)
- [File System Access](file-system-access.md)
