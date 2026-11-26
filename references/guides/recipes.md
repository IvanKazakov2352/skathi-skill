# Recipes

> Short, complete answers to things a desktop app does: open the files it was started with, handle a deep link, show the window on a global shortcut, badge the icon, remember the theme, open and save a file, react to going offline, fill an About box, open a link in the browser.

Source: https://skathi.land/guides/recipes/


Each recipe is one file you can copy. They use no framework, so the same file works in a Vue and in
a Svelte app: call the function where the app starts, and keep what a template shows in a `ref` or
`$state`. Every recipe links to the reference for the platforms and the edge cases.

## Open the files the app was started with

A file dropped on the app's icon, or passed on the command line, arrives in
[`appLaunch.paths`](../app-api/launch-argv.md). With [`"singleInstance": true`](../window-api/config-single-instance.md)
in sk.config.json a later launch does not start a second copy: its files arrive in the
[`launch`](../app-api/launch-event.md) event of the one that is running.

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
[`registerProtocol()`](../app-api/launch-register-protocol.md) claims the scheme for the current user;
the link is [`appLaunch.url`](../app-api/launch-url.md) at start and `url` of the `launch` event later.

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
      // Not on this platform yet: the app works without links.
    }
  }
  route(appLaunch.url, go);
  appLaunch.addEventListener("launch", (event) => {
    route((event as SkLaunchEvent).url, go);
    appWindow.show();
  });
}
```

Custom schemes work on Windows. On macOS and Linux `registerProtocol()` throws, which the recipe
ignores, and no link arrives. A link is input too: route only the paths the app knows.

## Show the window on a global shortcut

[`appHotkeys`](../app-api/app-hotkeys.md) fires while another app has the focus. Keys are Windows
virtual-key codes on every platform, so the same binding works on macOS.

```ts title="showHotkey.ts"
import { appHotkeys, appWindow } from "skathi:app";

const CTRL = 0xa2;
const SHIFT = 0xa0;
const SPACE = 0x20;

export function showOnHotkey(): () => void {
  if (!appHotkeys.available) return () => {};
  appHotkeys.setBindings([
    {
      id: "show",
      chord: {
        buttons: [
          { device: 0, code: CTRL },
          { device: 0, code: SHIFT },
          { device: 0, code: SPACE },
        ],
      },
    },
  ]);
  return appHotkeys.onFired((event) => {
    if (event.id === "show" && event.phase === "down") appWindow.show();
  });
}
```

Call the function it returns to stop listening. On macOS the user has to grant Accessibility access
first: [`appHotkeys.status()`](../app-api/hotkeys-status.md) says whether they have. Let the user choose
the chord with [`captureOnce()`](../app-api/hotkeys-capture-once.md) when the default can collide with
another app's.

## Show an unread count

[`navigator.setAppBadge()`](../web-platform/navigator-set-app-badge.md) puts a number on the taskbar
button or the Dock icon, on Windows and macOS. The tray tooltip says the same in words.

```ts title="unreadBadge.ts"
import { appTray, appWindow } from "skathi:app";

export function showUnread(count: number): void {
  if (count > 0) void navigator.setAppBadge(count);
  else void navigator.clearAppBadge();

  if (!appTray.available) return;
  appTray.set({
    tooltip: count > 0 ? `${count} unread` : "No unread messages",
    onClick: () => appWindow.show(),
  });
}
```

[`appTray.set()`](../app-api/tray-set.md) replaces the whole tray: an app with a tray menu passes the
menu in the same call.

## Remember the theme

[`appWindow.theme`](../window-api/theme.md) forces light or dark, or follows the system. It starts at
`system` on every launch, so the choice is the app's to keep.

```ts title="themeChoice.ts"
import { appWindow } from "skathi:app";

type Theme = "system" | "light" | "dark";

const KEY = "theme";
const isTheme = (value: unknown): value is Theme => value === "system" || value === "light" || value === "dark";

export function restoreTheme(): Theme {
  const saved = localStorage.getItem(KEY);
  const theme = isTheme(saved) ? saved : "system";
  appWindow.theme = theme;
  return theme;
}

export function chooseTheme(theme: Theme): void {
  appWindow.theme = theme;
  localStorage.setItem(KEY, theme);
}
```

Call `restoreTheme()` before the app mounts, so the first frame is already in the right scheme.
Stylesheets need nothing special: `@media (prefers-color-scheme: dark)` follows the property.

## Open and save a text file

The [File System Access](../web-platform/file-system-access.md) pickers are the system's dialogs. A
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

## React to going offline

[`network`](../std/network.md) knows more than `navigator.onLine`: a Wi-Fi network without internet and
a hotel's sign-in page are both "online" to the browser API.

```ts title="offline.ts"
import { network } from "skathi:network";

export type Reach = "online" | "no-internet" | "sign-in" | "offline";

function reach(): Reach {
  if (!network.online) return "offline";
  if (network.internet === "portal") return "sign-in";
  return network.internet === "limited" || network.internet === "none" ? "no-internet" : "online";
}

export function watchReach(show: (reach: Reach) => void): () => void {
  const update = () => show(reach());
  update();
  network.addEventListener("change", update);
  return () => network.removeEventListener("change", update);
}
```

This is the operating system's opinion. An app that needs its own server still finds out by asking
its server.

## Fill an About box

```ts title="about.ts"
import { app } from "skathi:app";
import { os } from "skathi:os";
import { Runtime, runtime } from "skathi:runtime";

export function aboutLines(): string[] {
  return [
    `Version ${app.getVersion()}`,
    `Skathi ${runtime.version}${Runtime.isAot() ? ", AOT" : ""}`,
    `${os.platform} ${os.release}, ${os.arch}`,
  ];
}
```

[`app.getVersion()`](../std/app-get-version.md) is the app's version from sk.config.json or
package.json, [`runtime.version`](../std/runtime.md) is Skathi's, and [`os`](../std/os.md) describes the
machine. The same three lines belong in a bug report.

## Open a link in the browser

`window.open()` never opens a window in a Skathi app: an `http:`, `https:` or `mailto:` URL goes to
the system browser or mail client. A plain [`<a href>`](../elements/links.md) does the same without code.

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
opening a file or showing it in its folder, there is [`appShell`](../app-api/app-shell.md).

## More

Longer walkthroughs of the same kind are guides of their own:
[hiding to the tray on close](closing-and-background.md#hide-instead-of-quitting),
[asking before closing with unsaved changes](closing-and-background.md#ask-before-closing-with-unsaved-changes),
[remembering the window's place](windows.md), [a custom title bar](custom-title-bar.md)
and [dropping files into the window](file-drop.md).
