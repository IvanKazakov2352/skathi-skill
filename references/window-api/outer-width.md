# window.outerWidth / outerHeight

> Reads the size of the main window, frame included, in CSS px.

Source: https://skathi.land/window-api/outer-width/

- Kind: Property (Main window)
- Status in Skathi: Partial since 0.2.0
- Platforms: Windows: supported, macOS: partial, Linux: partial
- MDN: https://developer.mozilla.org/docs/Web/API/Window/outerWidth

## Syntax

```ts
readonly window.outerWidth: number
readonly window.outerHeight: number
```

## Behavior

- The values are rounded. They are not reactive; read `appWindow.getBounds()` for that.

## Examples

### Log the window size at startup

```ts
addEventListener("load", () => {
  console.info("window " + outerWidth + "x" + outerHeight + ", content " + innerWidth + "x" + innerHeight);
});
```

## Limitations

- On macOS and Linux, it equals the content bounds.

## Related

- [window.innerWidth / innerHeight](inner-width.md)
- [appWindow.getBounds()](get-bounds.md)
- [window.screenX / screenY](screen-x.md)
