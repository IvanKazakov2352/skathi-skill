# getScreenDetails

> Lists the displays and says which one holds the window (Window Management API).

Source: https://skathi.land/web-platform/get-screen-details/

- Kind: Method (System integration)
- Status in Skathi: Supported since 0.11.0
- Platforms: Windows: supported, macOS: supported, Linux: partial
- Experimental on the web.
- MDN: https://developer.mozilla.org/docs/Web/API/Window/getScreenDetails

## Syntax

```ts
getScreenDetails(): Promise<ScreenDetails>
```

## Behavior

- See [window.getScreenDetails()](../window-api/get-screen-details.md) for the coordinates and each platform's values.

## Limitations

- Linux: `label` is empty, `isInternal` is `false`, and `devicePixelRatio` is the main window's for every display.

## Types

### Screen

```ts
interface Screen extends EventTarget {
    readonly width: number;
    readonly height: number;
    readonly availWidth: number;
    readonly availHeight: number;
    readonly availLeft: number;
    readonly availTop: number;
    readonly colorDepth: number;
    readonly pixelDepth: number;
    readonly isExtended: boolean;
    readonly orientation: ScreenOrientation;
}
new Screen(): Screen
```
