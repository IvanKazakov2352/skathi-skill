# File System Access

> Opens files and folders on the user's disk through pickers, and reads and writes them through handles.

Source: https://skathi.land/web-platform/file-system-access/

- Kind: API (Storage and files)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Experimental on the web.
- MDN: https://developer.mozilla.org/docs/Web/API/Window/showOpenFilePicker

## Behavior

- Restored handles are granted on a user activation without a prompt.

## Examples

### Open a text document and save it back

Call both from click or key handlers: a picker needs a user gesture.

```ts
let current: FileSystemFileHandle | null = null;
const types = [{ description: "Markdown", accept: { "text/markdown": [".md", ".markdown"] } }];

export async function openDocument(): Promise<string> {
  [current] = await showOpenFilePicker({ types, id: "documents" });
  return (await current.getFile()).text();
}

export async function saveDocument(text: string) {
  current ??= await showSaveFilePicker({ types, suggestedName: "Untitled.md" });
  const writable = await current.createWritable();
  await writable.write(text);
  await writable.close();
}
```

### List the images in a folder

```ts
export async function pickPhotoFolder(): Promise<File[]> {
  const folder = await showDirectoryPicker({ startIn: "pictures" });
  const photos: File[] = [];
  for await (const [name, handle] of folder.entries()) {
    if (handle.kind === "file" && /\.(jpe?g|png|webp)$/i.test(name)) photos.push(await handle.getFile());
  }
  return photos;
}
```

### Reopen the last project folder on the next launch

A handle survives the structured clone into IndexedDB. Call `reopenFolder` from a click: `requestPermission` on a restored handle rejects with a `SecurityError` without a user gesture.

```ts
const db = new Promise<IDBDatabase>((resolve) => {
  const open = indexedDB.open("project", 1);
  open.onupgradeneeded = () => open.result.createObjectStore("handles");
  open.onsuccess = () => resolve(open.result);
});

export async function rememberFolder(folder: FileSystemDirectoryHandle) {
  (await db).transaction("handles", "readwrite").objectStore("handles").put(folder, "last");
}

export async function reopenFolder(): Promise<FileSystemDirectoryHandle | null> {
  const get = (await db).transaction("handles").objectStore("handles").get("last");
  const folder = await new Promise<FileSystemDirectoryHandle | undefined>((r) => (get.onsuccess = () => r(get.result)));
  if (!folder || (await folder.requestPermission({ mode: "readwrite" })) !== "granted") return null;
  return folder;
}
```

## Edge cases

- Without a user gesture every picker rejects with a `SecurityError` and no dialog opens. Options are checked first, so a bad option rejects with a `TypeError` even then.
- Cancelling a picker rejects with an `AbortError`; asking for a second picker while one is open rejects with a `NotAllowedError`.
- An extension in `accept` must start with a dot, an `id` may hold at most 32 letters, digits, `_` or `-`, `startIn` must be a handle or one of `desktop`, `documents`, `downloads`, `music`, `pictures` and `videos`, and `excludeAcceptAllOption: true` needs `types`. Otherwise the call rejects with a `TypeError`.
- A writable stream writes to a `.vnswap` file beside the target, which stays untouched until `close()` replaces it in one step. `abort()`, a crash or a stream collected without `close()` leaves the file as it was.
- A user gesture is a mouse press or a key press, other than Escape or a lone modifier, in the last 5 seconds; `el.click()` and `dispatchEvent` do not count. Opening a picker uses the gesture up, so a second picker from the same click rejects with a `SecurityError`.

## Related

- [structuredClone](structured-clone.md)
- [<input type=file>](input-type-file.md)
- [navigator.userActivation](navigator-user-activation.md)
