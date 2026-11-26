# IndexedDB

> A transactional database of structured data and files.

Source: https://skathi.land/web-platform/indexed-db/

- Kind: API (Storage and files)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- MDN: https://developer.mozilla.org/docs/Web/API/Window/indexedDB

## Examples

### Store and list notes

The `Date` comes back as a `Date`: values go through the structured clone.

```ts
type Note = { id?: number; title: string; updated: Date };

function req<T>(r: IDBRequest<T>): Promise<T> {
  return new Promise((resolve, reject) => {
    r.onsuccess = () => resolve(r.result);
    r.onerror = () => reject(r.error);
  });
}

const open = indexedDB.open("notes", 1);
open.onupgradeneeded = () => open.result.createObjectStore("notes", { keyPath: "id", autoIncrement: true });
const db = req(open);

export async function addNote(title: string) {
  const store = (await db).transaction("notes", "readwrite").objectStore("notes");
  return req(store.add({ title, updated: new Date() }));
}

export async function allNotes(): Promise<Note[]> {
  return req((await db).transaction("notes").objectStore("notes").getAll());
}
```

### Add an index in a later version

A connection still open on version 1 gets `versionchange` and is closed, so the upgrade is not blocked.

```ts
const open = indexedDB.open("notes", 2);

open.onupgradeneeded = (e) => {
  const db = open.result;
  if (e.oldVersion < 1) db.createObjectStore("notes", { keyPath: "id", autoIncrement: true });
  const notes = open.transaction!.objectStore("notes");
  if (!notes.indexNames.contains("byTag")) notes.createIndex("byTag", "tags", { multiEntry: true });
};
```

## Edge cases

- Databases live in the `indexeddb` folder inside the `localStorage` folder and follow its encryption. Both are fixed at the first `indexedDB` call, so call `appStorage.setStorageFolder` before it.
- A transaction created in a timer or `requestAnimationFrame` callback stays active until the end of that frame's pump, not the end of the callback. Code that expects a `TransactionInactiveError` from a later callback in the same frame does not get one.
- One `readwrite` transaction runs per database at a time; others wait for it.
- A second instance of the app on the same storage folder fails `open()` and `databases()` with an `UnknownError` and logs an advisory.
- `getAllRecords()` and the options-dictionary form of `getAll()` are not available.

## Related

- [localStorage](local-storage.md)
- [navigator.storage](navigator-storage.md)
