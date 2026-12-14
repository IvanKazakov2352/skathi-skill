# App and system

> Recipes for the app's place in the system: badge the icon with an unread count, remember the theme, react to going offline, fill an About box.

Source: https://skathi.land/guides/recipes/app-and-system/


Small things the app tells the system, or asks it. The TypeScript recipes work in both Vue and Svelte apps. Call them where the app starts and keep
template state in a `ref` or `$state`. Component examples have a tab for each framework.

## Show an unread count

[`navigator.setAppBadge()`](../../web-platform/navigator-set-app-badge.md) puts a number on the taskbar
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

[`appTray.set()`](../../app-api/tray-set.md) replaces the whole tray: an app with a tray menu passes the
menu in the same call.

## Remember the theme

[`appWindow.theme`](../../window-api/theme.md) forces light or dark, or follows the system. It starts at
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

## React to going offline

[`network`](../../std/network.md) knows more than `navigator.onLine`: a Wi-Fi network without internet and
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

[`app.getVersion()`](../../std/app-get-version.md) is the app's version from sk.config.json or
package.json, [`runtime.version`](../../std/runtime.md) is Skathi's, and [`os`](../../std/os.md) describes the
machine. The same three lines belong in a bug report.
