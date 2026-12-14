# File System Access

> Opens files and folders on the user's disk through pickers, and reads and writes them through handles.

Source: https://skathi.land/web-platform/file-system-access/

- Kind: API (Storage and files)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Editions: Desktop only. [Editions](../guides/editions.md)
- Experimental on the web.
- MDN: https://developer.mozilla.org/docs/Web/API/Window/showOpenFilePicker

## Behavior

- Restored handles are granted on a user activation without a prompt.
- Two Skathi extensions to the picker options: `startIn` also takes an absolute path (a folder, or a file to start in its folder), and `title` sets the dialog's title (`IFileDialog::SetTitle` on Windows, the panel's title and message on macOS, the portal's title on Linux). Browsers ignore `title` and reject a path in `startIn` with a `TypeError` before using the gesture, so retrying without it in the `catch` still opens the picker.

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

### Pick a subtitle file next to the film that is playing

`startIn` as a path and `title` are Skathi extensions. Given a file, the dialog opens in its folder. Where paths are not taken, the first call rejects with a `TypeError` without using the gesture, and the second opens the picker without them.

```ts
export async function pickSubtitles(filmPath: string): Promise<File | null> {
  const types = [{ description: "Subtitles", accept: { "text/plain": [".srt", ".vtt", ".ass"] } }];
  const options = { types, startIn: filmPath, title: "Choose a subtitle file" };
  try {
    const [handle] = await showOpenFilePicker(options).catch((e) => {
      if (e.name !== "TypeError") throw e;
      return showOpenFilePicker({ types });
    });
    if (!handle) return null;
    return handle.getFile();
  } catch (e) {
    if (e instanceof DOMException && e.name === "AbortError") return null;
    throw e;
  }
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
- An extension in `accept` must start with a dot, an `id` may hold at most 32 letters, digits, `_` or `-`, `startIn` must be a handle, an absolute path or one of `desktop`, `documents`, `downloads`, `music`, `pictures` and `videos`, and `excludeAcceptAllOption: true` needs `types`. Otherwise the call rejects with a `TypeError`.
- A writable stream writes to a `.vnswap` file beside the target, which stays untouched until `close()` replaces it in one step. `abort()`, a crash or a stream collected without `close()` leaves the file as it was.
- A user gesture is a mouse press or a key press, other than Escape or a lone modifier, in the last 5 seconds; `el.click()` and `dispatchEvent` do not count. Opening a picker uses the gesture up, so a second picker from the same click rejects with a `SecurityError`.
- Skathi's own callbacks for a user's action outside the page count as a gesture too, with the same 5 seconds: a tray icon's `onClick` and a tray item's `onSelect`, an `appHotkeys` `onFired` listener for the `down` phase, the `launch` event whose `source` is `"second-instance"` or `"open-file"`, and a `navigator.mediaSession` action handler. An embedder grants the same for its own native events with `skathi::js::grant_user_activation` ([Native API](../embedding/native-api.md#events-the-user-caused)).
- For these callbacks the 5 seconds run from the moment Skathi calls the page, not from the callback's last `await`: a handler that awaits something slow before calling the picker can outlive the gesture and get a `SecurityError`, as in a browser. Call the picker first, or before the long wait.

## Types

### DirectoryPickerOptions

```ts
interface DirectoryPickerOptions {
    id?: string;
    /** A Skathi extension besides the web values: an absolute path, of a folder or of a file in it. */
    startIn?: WellKnownDirectory | FileSystemHandle | (string & {});
    /** A Skathi extension: the dialog's title. Browsers ignore it. */
    title?: string;
    mode?: "read" | "readwrite";
}
```

### FileSystemCreateWritableOptions

```ts
interface FileSystemCreateWritableOptions {
    keepExistingData?: boolean;
}
```

### FileSystemHandlePermissionDescriptor

```ts
interface FileSystemHandlePermissionDescriptor {
    mode?: "read" | "readwrite";
}
```

### FileSystemWriteChunkType

```ts
type FileSystemWriteChunkType = BufferSource | Blob | string | WriteParams;
```

### OpenFilePickerOptions

```ts
interface OpenFilePickerOptions extends FilePickerOptions {
    multiple?: boolean;
}
```

### PermissionState

```ts
type PermissionState = "granted" | "denied" | "prompt";
```

### SaveFilePickerOptions

```ts
interface SaveFilePickerOptions extends FilePickerOptions {
    suggestedName?: string;
}
```

## Related

- [structuredClone](structured-clone.md)
- [<input type=file>](input-type-file.md)
- [navigator.userActivation](navigator-user-activation.md)
