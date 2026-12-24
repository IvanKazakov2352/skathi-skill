# Files and links

> Recipes for files and links: open the files the app was started with, handle a deep link, open and save a text file, open a link in the browser.

Source: https://skathi.land/guides/recipes/files-and-links/


What arrives from outside the app, and what it hands back to the system. The TypeScript recipes work in both Vue and Svelte apps. Call them where the app starts and keep
template state in a `ref` or `$state`. Component examples have a tab for each framework.

## Open the files the app was started with

A file dropped on the app's icon, or passed on the command line, arrives in
[`appLaunch.paths`](../../app-api/launch-argv.md). With [`"singleInstance": true`](../../window-api/config-single-instance.md)
in sk.config.json a later launch does not start a second copy: its files arrive in the
[`launch`](../../app-api/launch-event.md) event of the one that is running.

```ts title="openFiles.ts"
import { appLaunch, appWindow } from "skathi:app";
import type { SkLaunchEvent } from "@skathi-native/runtime";

export function openLaunchedFiles(open: (path: string) => void): void {
  appLaunch.paths.forEach(open);
  appLaunch.addEventListener("launch", (event) => {
    (event as SkLaunchEvent).paths.forEach(open);
    appWindow.show();
  });
}
```

The paths come from whoever started the app, so treat them as input: check the extension and that
the file opens before trusting its contents.

## Handle a deep link

A link such as `notes://open/42` in a browser or a chat starts the app, or reaches the running one.
[`registerProtocol()`](../../app-api/launch-register-protocol.md) claims the scheme for the current user;
the link is [`appLaunch.url`](../../app-api/launch-url.md) at start and `url` of the `launch` event later.

```ts title="deepLink.ts"
import { appLaunch, appWindow } from "skathi:app";
import type { SkLaunchEvent } from "@skathi-native/runtime";

const SCHEME = "notes";

function route(link: string | null, go: (url: URL) => void): void {
  if (!link) return;
  let url: URL;
  try {
    url = new URL(link);
  } catch {
    return;
  }
  if (url.protocol === `${SCHEME}:`) go(url);
}

export function handleDeepLinks(go: (url: URL) => void): void {
  if (!appLaunch.isProtocolRegistered(SCHEME)) {
    try {
      appLaunch.registerProtocol(SCHEME);
    } catch {
      // Linux, or a macOS bundle that does not declare the scheme: the app works without links.
    }
  }
  route(appLaunch.url, go);
  appLaunch.addEventListener("launch", (event) => {
    route((event as SkLaunchEvent).url, go);
    appWindow.show();
  });
}
```

Custom schemes work on Windows and macOS. On macOS the app must also declare the scheme: list it in
[`"protocols"`](../../sk-config.md#protocols) in sk.config.json, which `sk build` writes into the bundle. On Linux
`registerProtocol()` throws, which the recipe ignores, and no link arrives. A link is input too: route
only the paths the app knows.

## Open and save a text file

The [File System Access](../../web-platform/file-system-access.md) pickers are the system's dialogs. A
handle keeps the access, so the second save writes to the same file without asking again.

```ts title="textFile.ts"
const TYPES = [{ description: "Text", accept: { "text/plain": [".txt", ".md"] } }];

let current: FileSystemFileHandle | undefined;

export async function openText(): Promise<string | null> {
  let handle: FileSystemFileHandle | undefined;
  try {
    [handle] = await showOpenFilePicker({ types: TYPES });
  } catch {
    return null;
  }
  if (!handle) return null;
  current = handle;
  return (await handle.getFile()).text();
}

export async function saveText(text: string): Promise<boolean> {
  try {
    current ??= await showSaveFilePicker({ suggestedName: "Untitled.txt", types: TYPES });
  } catch {
    return false;
  }
  const writable = await current.createWritable();
  await writable.write(text);
  await writable.close();
  return true;
}
```

A picker rejects when the user cancels it, which is why both calls are in a `try`. Open one from a
click or a key press: it needs a user activation, as in a browser.

## Open a link in the browser

`window.open()` never opens a window in a Skathi app: an `http:`, `https:` or `mailto:` URL goes to
the system browser or mail client. A plain [`<a href>`](../../elements/links.md) does the same without code.

```ts title="openLink.ts"
export function openInBrowser(href: string): void {
  let url: URL;
  try {
    url = new URL(href);
  } catch {
    return;
  }
  if (url.protocol === "https:" || url.protocol === "http:" || url.protocol === "mailto:") window.open(url.href);
}
```

The check matters when the address comes from a message or a server. For other schemes, and for
opening a file or showing it in its folder, there is [`appShell`](../../app-api/app-shell.md).
