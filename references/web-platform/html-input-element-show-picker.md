# HTMLInputElement.showPicker()

> Opens an input's picker from script.

Source: https://skathi.land/web-platform/html-input-element-show-picker/

- Kind: Method (DOM and events)
- Status in Skathi: Supported since 0.5.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- MDN: https://developer.mozilla.org/docs/Web/API/HTMLInputElement/showPicker

## Syntax

```ts
HTMLInputElement.showPicker(): void
```

## Behavior

- Opens the color picker of `<input type=color>` and the file dialog of `<input type=file>`, after the `showpicker` event of a color input.
- Needs a user gesture: without one it throws a `NotAllowedError`, and on a disabled input an `InvalidStateError`.

## Limitations

- Other input types have no picker: the call does nothing, with an advisory.

## Related

- [<input type=color>](input-type-color.md)
- [<input type=file>](input-type-file.md)
- [showpicker](showpicker.md)
