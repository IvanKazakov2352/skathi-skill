# contenteditable

> Lets the user edit an element's content in place.

Source: https://skathi.land/web-platform/contenteditable/

- Kind: API (DOM and events)
- Status in Skathi: Not planned
- Platforms: Windows: not planned, macOS: not planned, Linux: not planned
- MDN: https://developer.mozilla.org/docs/Web/HTML/Reference/Global_attributes/contenteditable

## Behavior

- The attribute only makes the element focusable: typing, pasting and IME input change nothing.

## Limitations

- `isContentEditable`, `document.execCommand()` and `document.designMode` do not exist.
- Editors built on contenteditable do not work: CodeMirror, ProseMirror, Tiptap, Lexical, Quill, Slate and the like.

## Instead

For formatted text use [`<sk-editor>`](../elements/sk-editor.md): marks, inline elements as atoms, line blocks and transactions, with IME, undo and the clipboard. For plain text use `<input>` or `<textarea>`.

## Related

- [Selection](selection.md)
- [InputEvent](input-event.md)
