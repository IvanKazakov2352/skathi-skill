# FormData

> A set of form fields and files, to send with a request.

Source: https://skathi.land/web-platform/form-data/

- Kind: Interface (Streams, binary data and encoding)
- Status in Skathi: Partial since 0.2.0
- Platforms: Windows: partial, macOS: partial, Linux: partial
- MDN: https://developer.mozilla.org/docs/Web/API/FormData
- [Rust source](https://github.com/argon-chat/redjs/blob/master/redjs/src/webapi/formdata.rs)

## Syntax

```ts
interface FormData extends Iterable<[
    string,
    string | File
]> {
    append(name: string, value: string | Blob, fileName?: string): void;
    delete(name: string): void;
    get(name: string): string | File | null;
    getAll(name: string): (string | File)[];
    has(name: string): boolean;
    set(name: string, value: string | Blob, fileName?: string): void;
    forEach(callbackfn: (value: string | File, key: string, parent: FormData) => void, thisArg?: unknown): void;
    entries(): IterableIterator<[
        string,
        string | File
    ]>;
    keys(): IterableIterator<string>;
    values(): IterableIterator<string | File>;
}
new FormData(): FormData
```

## Examples

### Upload a post with an attachment

```ts
const form = new FormData();
form.append("title", title);
form.append("attachment", file);
form.append("thumbnail", thumbnailBlob, "thumb.png");
const res = await fetch("https://api.example.com/v1/posts", { method: "POST", body: form });
```

## Edge cases

- As a body it sets `multipart/form-data` with its boundary. A `Content-Type` you set yourself is kept as is, without the boundary.
- A `Blob` value becomes a `File` named `"blob"`, and a third argument renames it. Only a `File` appended without a name comes back from `get()` as the same object.
- A file name with a value that is not a `Blob` throws a `TypeError`.

## Limitations

- `new FormData(form)` throws a `TypeError`: build the entries with `append`.

## Related

- [fetch](fetch.md)
