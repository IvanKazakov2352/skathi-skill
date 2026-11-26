# showpicker

> Fired at a color input before its picker opens; cancel it to show your own picker.

Source: https://skathi.land/web-platform/showpicker/

- Kind: Event (DOM and events)
- Status in Skathi: Supported since 0.5.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. A browser does not have it, and code that uses it fails there.

## Behavior

- Bubbles and is cancelable. It fires for a click, Enter, Space, a `<label>` and `showPicker()`, after the user-gesture check.
- After `preventDefault()` nothing opens; set `value` and dispatch `input` and `change` from your own picker.

## Related

- [<input type=color>](input-type-color.md)
- [HTMLInputElement.showPicker()](html-input-element-show-picker.md)
