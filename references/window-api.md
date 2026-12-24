# Window API

> Every method, property, event, component prop and startup option for Skathi's windows, with platform support and examples.

Source: https://skathi.land/window-api/

What a Skathi app can do with its windows: the main window (`appWindow`), its events, the startup
options in `sk.config.json`, custom title bars, pop-out windows (`<SkWindow>`) and the taskbar or dock.
For the concepts and complete scenarios, start with the [Windows guide](guides/windows.md).

Every entry has its own page: the signature, the support on Windows, macOS and Linux, the release it
arrived in, examples and the edge cases worth knowing.

## Main window

`appWindow` and the window globals (`innerWidth`, `screen`, `document.title`, the Fullscreen API) address the primary window even in a pop-out's event handler, unless a method takes an explicit window id. Window dimensions are in CSS px. Verbs return at once. Inside an input handler they apply in the same frame, otherwise at the top of the next one. On Linux under Wayland, the compositor does not let an app place, hide or pin its window. Each entry lists what it does there instead. See [Windows](guides/windows.md).

| Name | Status | Platforms | Since | Notes |
| --- | --- | --- | --- | --- |
| [`appWindow.setMinSize()`](window-api/set-min-size.md) | Supported | all | 0.6.0 |  |
| [`appWindow.setMaxSize()`](window-api/set-max-size.md) | Supported | all | 0.6.0 |  |
| [`appWindow.setAspectRatio()`](window-api/set-aspect-ratio.md) | Supported | all | 0.6.0 |  |
| [`appWindow.pinchResize`](window-api/pinch-resize.md) | Partial | Windows, macOS, Linux | 0.13.0 |  |
| [`appWindow.setWindowButtonsVisible()`](window-api/set-window-buttons-visible.md) | Partial | Windows, macOS, Linux | 0.6.0 |  |
| [`appWindow.getWindowButtonsRect()`](window-api/get-window-buttons-rect.md) | Partial | Windows, macOS, Linux | 0.6.0 |  |
| [`appWindow.setTrafficLightPosition()`](window-api/set-traffic-light-position.md) | Partial | macOS | 0.6.0 |  |
| [`appWindow.opacity`](window-api/opacity.md) | Partial | Windows, macOS, Linux | 0.6.0 |  |
| [`appWindow.visibleOnAllWorkspaces`](window-api/visible-on-all-workspaces.md) | Partial | macOS, Linux | 0.6.0 |  |
| [`appWindow`](window-api/app-window.md) | Partial | Windows, macOS, Linux | 0.2.0 | On Linux under Wayland, the verbs that place, hide or pin the window fall back or do nothing; each entry lists the gap. |
| [`getCurrentWindow()`](window-api/get-current-window.md) | Supported | all | 0.2.0 |  |
| [`appWindow.minimize()`](window-api/minimize.md) | Partial | Windows, macOS, Linux | 0.2.0 | On Linux under Wayland, the compositor may refuse it. When it minimizes, `isMinimized()` stays `false` and no `minimize`, `restore` or `visibilitychange` event fires. |
| [`appWindow.maximize()`](window-api/maximize.md) | Supported | all | 0.2.0 |  |
| [`appWindow.unmaximize()`](window-api/unmaximize.md) | Partial | Windows, macOS, Linux | 0.2.0; macOS, Linux 0.3.0 | On Linux under Wayland, a minimized window is not known as minimized, so it is not restored. |
| [`appWindow.toggleMaximize()`](window-api/toggle-maximize.md) | Supported | all | 0.2.0; macOS, Linux 0.3.0 |  |
| [`appWindow.restore()`](window-api/restore.md) | Partial | Windows, macOS, Linux | 0.2.0; macOS, Linux 0.3.0 | On Linux under Wayland, a minimized window is not known as minimized, so it is not restored. |
| [`appWindow.close()`](window-api/close.md) | Supported | all | 0.2.0 |  |
| [`appWindow.center()`](window-api/center.md) | Partial | Windows, macOS, Linux | 0.2.0; macOS, Linux 0.3.0 | On Linux under Wayland, it does nothing and prints an advisory: the compositor places the window. |
| [`appWindow.show()`](window-api/show.md) | Partial | Windows, macOS, Linux | 0.2.0 | On Linux under Wayland, `hide()` minimizes the window, and the compositor may only flag the window for attention instead of raising it. |
| [`appWindow.hide()`](window-api/hide.md) | Partial | Windows, macOS, Linux | 0.2.0; macOS, Linux 0.3.0 | On Linux under Wayland, it minimizes the window instead. The window stays in the taskbar, `isVisible()` stays `true` and no event fires. |
| [`appWindow.isVisible()`](window-api/is-visible.md) | Partial | Windows, macOS, Linux | 0.2.0; macOS, Linux 0.3.0 | On Linux under Wayland, it always returns `true`. |
| [`appWindow.setFullscreen()`](window-api/set-fullscreen.md) | Supported | all | 0.2.0 | On macOS, it is native fullscreen in its own Space, with the animation. The backdrop is not drawn there, so `effectiveBackdrop` reads `none`. On Linux, the window manager decides whether to grant it. |
| [`appWindow.isMaximized()`](window-api/is-maximized.md) | Supported | all | 0.2.0 |  |
| [`appWindow.isMinimized()`](window-api/is-minimized.md) | Partial | Windows, macOS, Linux | 0.2.0; macOS, Linux 0.3.0 | On Linux under Wayland, it always returns `false`. |
| [`appWindow.isFullscreen()`](window-api/is-fullscreen.md) | Supported | all | 0.2.0 |  |
| [`appWindow.isFocused()`](window-api/is-focused.md) | Supported | all | 0.2.0 |  |
| [`appWindow.getBounds()`](window-api/get-bounds.md) | Partial | Windows, macOS, Linux | 0.2.0 | On macOS and Linux, it equals the content bounds. On macOS, the frame includes the title bar. |
| [`appWindow.getContentBounds()`](window-api/get-content-bounds.md) | Partial | Windows, macOS, Linux | 0.2.0 | On macOS, it is the whole window frame, title bar included. On Linux under Wayland, the position is not reported reliably. |
| [`appWindow.setBounds()`](window-api/set-bounds.md) | Partial | Windows, macOS, Linux | 0.2.0; macOS, Linux 0.3.0 | On Linux under Wayland, the compositor places the window: a position is ignored with an advisory, and a size still applies. |
| [`appWindow.setContentBounds()`](window-api/set-content-bounds.md) | Partial | Windows, macOS, Linux | 0.2.0; macOS, Linux 0.3.0 | On Linux under Wayland, the compositor places the window: a position is ignored with an advisory, and a size still applies. |
| [`appWindow.title`](window-api/title.md) | Supported | all | 0.2.0 |  |
| [`appWindow.backdrop`](window-api/backdrop.md) | Partial | Windows, macOS, Linux | 0.2.0 | On macOS, `mica`, `mica-alt` and `acrylic` all draw the same behind-window blur; the getter still returns the name asked for. On Linux, `mica`, `mica-alt` and `acrylic` draw an opaque fill (`#202020` dark, `#f3f3f3` light), and `effectiveBackdrop` reads `none`. |
| [`appWindow.effectiveBackdrop`](window-api/effective-backdrop.md) | Supported | all | 0.2.0 |  |
| [`appWindow.theme`](window-api/theme.md) | Partial | Windows, macOS, Linux | 0.2.0 | On Linux, only `prefers-color-scheme` follows; nothing the OS draws changes. |
| [`appWindow.alwaysOnTop`](window-api/always-on-top.md) | Partial | Windows, macOS, Linux | 0.2.0; macOS, Linux 0.3.0 | On Linux under Wayland, setting `true` prints an advisory, and the getter stays `false`. |
| [`appWindow.hdrOutput`](window-api/hdr-output.md) | Partial | Windows, macOS | 0.12.0 | On Linux the window stays 8-bit. |
| [`appWindow.corner`](window-api/corner.md) | Partial | Windows | 0.15.0 | Windows 10, macOS and Linux keep the system's corners. A radius needs a `backdrop` of `transparent` or `none` and a hidden title bar: the system draws `mica`, `acrylic` and its own title bar over the whole frame. With those the window keeps the system's round corner and prints an advisory. The shadow stays the system's, which follows a corner of 8 px, and the space up to the radius is filled to match it. That suits the radius of a panel, about 20 to 30 px. With a much larger one, such as a pill, the shadow's square corners show. |
| [`appWindow.setFinalColorParams()`](window-api/set-final-color-params.md) | Supported | all | 0.14.0 |  |
| [`appWindow.scaleFactor`](window-api/scale-factor.md) | Supported | all | 0.2.0 |  |
| [`document.title`](window-api/document-title.md) | Supported | all | 0.2.0 |  |
| [`window.innerWidth / innerHeight`](window-api/inner-width.md) | Supported | all | 0.2.0 |  |
| [`window.outerWidth / outerHeight`](window-api/outer-width.md) | Partial | Windows, macOS, Linux | 0.2.0 | On macOS and Linux, it equals the content bounds. |
| [`window.screenX / screenY`](window-api/screen-x.md) | Partial | Windows, macOS, Linux | 0.2.0 | On macOS, it is the content bounds. On Linux under Wayland, the position is not reported reliably. |
| [`window.devicePixelRatio`](window-api/device-pixel-ratio.md) | Supported | all | 0.2.0 |  |
| [`window.resizeTo()`](window-api/resize-to.md) | Supported | all | 0.2.0 |  |
| [`window.resizeBy()`](window-api/resize-by.md) | Supported | all | 0.2.0 |  |
| [`window.moveTo()`](window-api/move-to.md) | Partial | Windows, macOS, Linux | 0.2.0; macOS, Linux 0.3.0 | On Linux under Wayland, it does nothing and prints an advisory: the compositor places the window. |
| [`window.moveBy()`](window-api/move-by.md) | Partial | Windows, macOS, Linux | 0.2.0; macOS, Linux 0.3.0 | On Linux under Wayland, it does nothing and prints an advisory: the compositor places the window. |
| [`window.close()`](window-api/window-close.md) | Supported | all | 0.2.0 |  |
| [`window.focus()`](window-api/window-focus.md) | Partial | Windows, macOS, Linux | 0.2.0 | On macOS, it bounces the Dock icon only when the app is not already active. On Linux, the attention request does nothing. |
| [`window.blur()`](window-api/window-blur.md) | Not planned | all |  | Minimize the window with `appWindow.minimize()`, or hide it with `appWindow.hide()`. |
| [`document.hasFocus()`](window-api/document-has-focus.md) | Supported | all | 0.2.0 |  |
| [`document.visibilityState / hidden`](window-api/document-visibility-state.md) | Partial | Windows, macOS, Linux | 0.2.0; macOS, Linux 0.3.0 | On macOS and Linux, a window that is covered or on another desktop stays `visible`. On Linux under Wayland, the page is always `visible`: the compositor reports neither minimized nor hidden. |
| [`window.screen`](window-api/screen.md) | Supported | all | 0.2.0 |  |
| [`performCrash()`](window-api/perform-crash.md) | Supported | all | 0.12.0 |  |
| [`window.getScreenDetails()`](window-api/get-screen-details.md) | Partial | Windows, macOS, Linux | 0.11.0 | Linux: `label` is empty, `isInternal` is `false`, and `devicePixelRatio` is the main window's for every display. Under Wayland the displays have the compositor's positions, but the window's own position is unknown, so the two cannot be compared. |
| [`screen.orientation`](window-api/screen-orientation.md) | Supported | all | 0.2.0 |  |
| [`window.matchMedia()`](window-api/match-media.md) | Supported | all | 0.2.0 |  |
| [`Element.requestFullscreen()`](window-api/request-fullscreen.md) | Supported | all | 0.2.0 |  |
| [`document.exitFullscreen()`](window-api/exit-fullscreen.md) | Supported | all | 0.2.0 |  |
| [`document.fullscreenElement`](window-api/fullscreen-element.md) | Supported | all | 0.2.0 |  |
| [`document.fullscreenEnabled`](window-api/fullscreen-enabled.md) | Supported | all | 0.2.0 |  |

## Window events

Most host events are plain `Event`s. The transition events `fullscreenwillchange` and `fullscreencancel` include the destination in `detail.fullscreen`. For the other events, read the new state from `appWindow` in the handler, where the getters are already current. In one frame they fire in a fixed order: `movestart` or `resizestart`, `resize`, `visibilitychange`, then `maximize` or `unmaximize`, `minimize` or `restore`, `fullscreenchange`, `backdropchange`, `focus` or `blur`, `move`, `geometrychange`, `moveend` or `resizeend`, and last the media query `change` events. Verbs called inside a handler apply on the next frame. See [Closing and running in the background](guides/closing-and-background.md).

| Name | Status | Platforms | Since | Notes |
| --- | --- | --- | --- | --- |
| [`fullscreenwillchange (appWindow)`](window-api/event-fullscreenwillchange.md) | Supported | all | 0.6.0 |  |
| [`fullscreencancel (appWindow)`](window-api/event-fullscreencancel.md) | Partial | macOS | 0.6.0 |  |
| [`close-requested`](window-api/event-close-requested.md) | Supported | all | 0.2.0 |  |
| [`beforeunload`](window-api/event-beforeunload.md) | Partial | all | 0.2.0 | To ask the user, cancel `close-requested` on `appWindow`, show the app's own dialog, and call `appWindow.close()` when they confirm. |
| [`pagehide`](window-api/event-pagehide.md) | Supported | all | 0.2.0 |  |
| [`unload`](window-api/event-unload.md) | Not planned | all |  | Listen to `pagehide`, or to `visibilitychange` for a window that goes to the background. |
| [`DOMContentLoaded / load`](window-api/event-load.md) | Supported | all | 0.2.0 |  |
| [`resize`](window-api/event-resize.md) | Supported | all | 0.2.0 |  |
| [`focus`](window-api/event-focus.md) | Supported | all | 0.2.0 |  |
| [`blur`](window-api/event-blur.md) | Supported | all | 0.2.0 |  |
| [`maximize`](window-api/event-maximize.md) | Supported | all | 0.2.0 |  |
| [`unmaximize`](window-api/event-unmaximize.md) | Supported | all | 0.2.0 |  |
| [`minimize`](window-api/event-minimize.md) | Partial | Windows, macOS, Linux | 0.2.0; macOS, Linux 0.3.0 | On Linux under Wayland, it never fires. Listen to `blur` there. |
| [`restore`](window-api/event-restore.md) | Partial | Windows, macOS, Linux | 0.2.0; macOS, Linux 0.3.0 | On Linux under Wayland, it never fires. Listen to `focus` there. |
| [`move`](window-api/event-move.md) | Partial | Windows, macOS, Linux | 0.2.0 |  |
| [`movestart / resizestart`](window-api/event-movestart.md) | Partial | all | 0.13.0 | macOS: a drag of the system title bar (`titleBarStyle: "default"`) fires neither event. A drag the app starts arrives together with its `moveend`, since AppKit runs it to the end before the next frame. Windows: a window drag a finger drives (`startDragging()` from a touch) fires neither event, nor `moveend`. |
| [`moveend / resizeend`](window-api/event-moveend.md) | Partial | all | 0.11.0 | macOS: a drag of the system title bar (`titleBarStyle: "default"`) fires no `moveend`: AppKit moves the window without telling the app when the drag ends. Linux: if the pointer leaves the window as the drag ends (the window stopped at a screen edge), it fires when the pointer next moves over the window. |
| [`fullscreenchange (appWindow)`](window-api/event-fullscreenchange.md) | Supported | all | 0.2.0 |  |
| [`fullscreenchange (element)`](window-api/event-document-fullscreenchange.md) | Supported | all | 0.2.0 |  |
| [`fullscreenerror`](window-api/event-fullscreenerror.md) | Not planned | all |  | Catch the rejection of the promise that `requestFullscreen()` returns. |
| [`backdropchange`](window-api/event-backdropchange.md) | Supported | all | 0.2.0 |  |
| [`visibilitychange`](window-api/event-visibilitychange.md) | Partial | Windows, macOS, Linux | 0.2.0; macOS, Linux 0.3.0 | On macOS and Linux, covering the window or moving it to another desktop does not fire it. On Linux under Wayland, it never fires. |
| [`change (MediaQueryList)`](window-api/event-change.md) | Supported | all | 0.2.0 |  |

## Startup configuration

The `window` block of `sk.config.json` is read once, before the main window opens, and a change needs a restart. It is the only place to set the size, the minimum size, `titleBarStyle`, `resizable`, `minimizable` and `maximizable`. A key the host does not know is ignored without a warning. `defineWindow()` applies the keys that can change at run time, after the window exists.

| Name | Status | Platforms | Since | Notes |
| --- | --- | --- | --- | --- |
| [`defineWindow()`](window-api/define-window.md) | Partial | Windows, macOS, Linux | 0.2.0 | On macOS and Linux, `backdrop` falls back as described under `appWindow.backdrop`, and on Linux `theme` as under `appWindow.theme`. On macOS, `titleBarOverlay` is ignored. On Linux under Wayland, `alwaysOnTop` prints an advisory and does nothing. |
| [`window`](window-api/config-window.md) | Supported | all | 0.2.0 |  |
| [`window.lowLatencySurface`](window-api/config-window-low-latency-surface.md) | Partial | macOS | 0.6.0 |  |
| [`window.hdrOutput`](window-api/config-window-hdr-output.md) | Partial | Windows, macOS | 0.12.0 | On Linux the window stays 8-bit. |
| [`window.corner`](window-api/config-window-corner.md) | Partial | Windows | 0.15.0 | Windows 10, macOS and Linux keep the system's corners. A radius needs a `backdrop` of `transparent` or `none` and a hidden title bar. |
| [`window.title`](window-api/config-window-title.md) | Supported | all | 0.2.0 |  |
| [`window.width`](window-api/config-window-width.md) | Supported | all | 0.2.0 |  |
| [`window.height`](window-api/config-window-height.md) | Supported | all | 0.2.0 |  |
| [`window.visibleOnAllWorkspaces`](window-api/config-window-visible-on-all-workspaces.md) | Partial | macOS, Linux | 0.6.0 |  |
| [`window.opacity`](window-api/config-window-opacity.md) | Partial | Windows, macOS, Linux | 0.6.0 |  |
| [`window.minWidth`](window-api/config-window-min-width.md) | Supported | all | 0.2.0 |  |
| [`window.minHeight`](window-api/config-window-min-height.md) | Supported | all | 0.2.0 |  |
| [`window.x`](window-api/config-window-x.md) | Partial | Windows, macOS, Linux | 0.4.0 | On Linux under Wayland, the compositor places the window and `x` is ignored. |
| [`window.y`](window-api/config-window-y.md) | Partial | Windows, macOS, Linux | 0.4.0 | On Linux under Wayland, the compositor places the window and `y` is ignored. |
| [`window.center`](window-api/config-window-center.md) | Partial | Windows, macOS, Linux | 0.4.0 | On Linux under Wayland, the compositor places the window. |
| [`window.monitor`](window-api/config-window-monitor.md) | Partial | Windows, macOS, Linux | 0.4.0 | On macOS and Linux, `"cursor"` opens on the primary monitor with an advisory. On Linux under Wayland, the compositor picks the monitor. |
| [`window.frame`](window-api/config-window-frame.md) | Not planned | all |  | Keep the default `titleBarStyle: "hidden"`, which hides the OS title bar and keeps the frame, and draw the title bar in the app. |
| [`window.titleBarStyle`](window-api/config-window-title-bar-style.md) | Supported | all | 0.2.0 |  |
| [`window.titleBarHeight`](window-api/config-window-title-bar-height.md) | Partial | Windows, macOS, Linux | 0.2.0 | On macOS, automatic traffic light placement follows height changes. An explicit position takes precedence. |
| [`window.titleBarFallback`](window-api/config-window-title-bar-fallback.md) | Supported | all | 0.2.0 |  |
| [`window.titleBarOverlay`](window-api/config-window-title-bar-overlay.md) | Partial | Windows, Linux | 0.2.0 | On macOS the height repositions the native traffic lights. Custom button colours and host-drawn controls are unavailable. |
| [`window.titleBarOverlay.height`](window-api/config-window-title-bar-overlay-height.md) | Partial | Windows, Linux | 0.2.0 | On macOS the height repositions the native traffic lights. Custom button colours and host-drawn controls are unavailable. |
| [`window.titleBarOverlay.color`](window-api/config-window-title-bar-overlay-color.md) | Partial | Windows, Linux | 0.2.0 | On macOS the height repositions the native traffic lights. Custom button colours and host-drawn controls are unavailable. |
| [`window.titleBarOverlay.symbolColor`](window-api/config-window-title-bar-overlay-symbol-color.md) | Partial | Windows, Linux | 0.2.0 | On macOS the height repositions the native traffic lights. Custom button colours and host-drawn controls are unavailable. |
| [`window.backdrop`](window-api/config-window-backdrop.md) | Partial | Windows, macOS, Linux | 0.2.0 | On macOS, the three materials draw the same behind-window blur. On Linux, the three materials draw an opaque fill. |
| [`window.theme`](window-api/config-window-theme.md) | Partial | Windows, macOS, Linux | 0.2.0 | On Linux, only `prefers-color-scheme` follows; nothing the OS draws changes. |
| [`window.resizable`](window-api/config-window-resizable.md) | Supported | all | 0.2.0; Linux 0.3.0 |  |
| [`window.minimizable`](window-api/config-window-minimizable.md) | Supported | all | 0.2.0; Linux 0.3.0 |  |
| [`window.maximizable`](window-api/config-window-maximizable.md) | Supported | all | 0.3.0 |  |
| [`window.alwaysOnTop`](window-api/config-window-always-on-top.md) | Partial | Windows, macOS, Linux | 0.2.0; macOS, Linux 0.3.0 | On Linux under Wayland, it prints an advisory and does nothing. |
| [`window.focus`](window-api/config-window-focus.md) | Partial | Windows, macOS, Linux | 0.2.0 | On Linux under Wayland, the compositor may refuse to raise the window. |
| [`window.devtools`](window-api/config-window-devtools.md) | Supported | all | 0.2.0 |  |
| [`singleInstance`](window-api/config-single-instance.md) | Supported | all | 0.2.0; macOS 0.3.0 |  |
| [`raiseOnSecondInstance`](window-api/config-raise-on-second-instance.md) | Partial | Windows, macOS, Linux | 0.2.0; macOS, Linux 0.3.0 | On Linux under Wayland, the compositor may only flag the window for attention instead of raising it. |

## Title bar and chrome

With the default `titleBarStyle: "hidden"`, the app draws its own title bar under the Window Controls Overlay model: `app-region` marks where the window drags, `--window-control` turns elements into caption buttons, and `env(titlebar-area-*)` and `navigator.windowControlsOverlay` describe the strip. On macOS, the traffic lights stay at the left of the strip, and the title bar area starts past them. See [Custom title bar](guides/custom-title-bar.md).

| Name | Status | Platforms | Since | Notes |
| --- | --- | --- | --- | --- |
| [`appWindow.chrome`](window-api/chrome.md) | Supported | all | 0.2.0 |  |
| [`appWindow.setTitleBarOverlay()`](window-api/set-title-bar-overlay.md) | Partial | Windows, macOS, Linux | 0.2.0 | On macOS the height repositions the native traffic lights. Custom button colours and host-drawn controls are unavailable. |
| [`appWindow.startDragging()`](window-api/start-dragging.md) | Supported | all | 0.2.0; macOS, Linux 0.3.0 |  |
| [`appWindow.startResizeDragging()`](window-api/start-resize-dragging.md) | Supported | all | 0.9.0; macOS 0.13.0 |  |
| [`appWindow.setProgressBar()`](window-api/set-progress-bar.md) | Supported | all | 0.11.0 | Linux: a dock that does not read the Unity launcher entry (GNOME's own dash, for one) shows nothing. In a host built without the `badge` feature it throws a `NotSupportedError`. |
| [`navigator.windowControlsOverlay`](window-api/window-controls-overlay.md) | Supported | all | 0.2.0 |  |
| [`navigator.windowControlsOverlay.visible`](window-api/visible.md) | Supported | all | 0.2.0 |  |
| [`navigator.windowControlsOverlay.getTitlebarAreaRect()`](window-api/get-titlebar-area-rect.md) | Supported | all | 0.2.0 |  |
| [`navigator.windowControlsOverlay.ongeometrychange`](window-api/ongeometrychange.md) | Supported | all | 0.2.0 |  |
| [`geometrychange`](window-api/event-geometrychange.md) | Supported | all | 0.2.0 |  |
| [`@media (display-mode)`](window-api/display-mode.md) | Supported | all | 0.2.0 |  |
| [`env(titlebar-area-*)`](window-api/env-titlebar-area.md) | Supported | all | 0.2.0 |  |
| [`app-region`](window-api/app-region.md) | Supported | all | 0.2.0; macOS 0.3.0 |  |
| [`--window-control`](window-api/window-control.md) | Supported | all | 0.2.0; macOS 0.3.0 |  |

## Pop-out windows

`<SkWindow>` paints part of the same component tree in a second OS window: one JS realm, one Vue or Svelte app, the same reactive state. Mounting the component opens the window and unmounting it closes it. CSS inside it is evaluated against the pop-out's own viewport, while `window.*` and `appWindow` still mean the main window. `taskbar`, `focusable` and `mapFromMain()` work on Windows and macOS, and `monitor` only on Windows. In Svelte the events are callback props such as `onclose` and the exposed values are `bind:` props. See [Pop-out windows](guides/pop-out-windows.md).

| Name | Status | Platforms | Since | Notes |
| --- | --- | --- | --- | --- |
| [`<SkWindow> maximized`](window-api/sk-window-maximized.md) | Supported | all | 0.2.0 |  |
| [`<SkWindow> minimized`](window-api/sk-window-minimized.md) | Partial | Windows, macOS | 0.2.0 |  |
| [`<SkWindow> minimize()`](window-api/sk-window-minimize.md) | Partial | Windows, macOS, Linux | 0.2.0 |  |
| [`<SkWindow> maximize()`](window-api/sk-window-maximize.md) | Supported | all | 0.2.0 |  |
| [`<SkWindow> unmaximize()`](window-api/sk-window-unmaximize.md) | Partial | Windows, macOS, Linux | 0.2.0 |  |
| [`<SkWindow> toggleMaximize()`](window-api/sk-window-toggle-maximize.md) | Supported | all | 0.2.0 |  |
| [`<SkWindow> restore()`](window-api/sk-window-restore.md) | Partial | Windows, macOS, Linux | 0.2.0 |  |
| [`<SkWindow @maximize>`](window-api/sk-window-event-maximize.md) | Supported | all | 0.2.0 |  |
| [`<SkWindow @unmaximize>`](window-api/sk-window-event-unmaximize.md) | Supported | all | 0.2.0 |  |
| [`<SkWindow @minimize>`](window-api/sk-window-event-minimize.md) | Partial | Windows, macOS | 0.2.0 |  |
| [`<SkWindow @restore>`](window-api/sk-window-event-restore.md) | Partial | Windows, macOS | 0.2.0 |  |
| [`<SkWindow> getBounds()`](window-api/sk-window-get-bounds.md) | Partial | Windows, macOS, Linux | 0.11.0 |  |
| [`<SkWindow> focus()`](window-api/sk-window-focus.md) | Partial | Windows, macOS, Linux | 0.11.0 |  |
| [`<SkWindow @move>`](window-api/sk-window-event-move.md) | Partial | Windows, macOS, Linux | 0.11.0 |  |
| [`<SkWindow corner>`](window-api/sk-window-corner.md) | Partial | Windows | 0.11.0 |  |
| [`<SkWindow shadow>`](window-api/sk-window-shadow.md) | Partial | macOS | 0.11.0 |  |
| [`<SkWindow maxWidth>`](window-api/sk-window-max-width.md) | Supported | all | 0.6.0 |  |
| [`<SkWindow maxHeight>`](window-api/sk-window-max-height.md) | Supported | all | 0.6.0 |  |
| [`<SkWindow aspectRatio>`](window-api/sk-window-aspect-ratio.md) | Supported | all | 0.6.0 |  |
| [`<SkWindow opacity>`](window-api/sk-window-opacity.md) | Partial | Windows, macOS, Linux | 0.6.0 |  |
| [`<SkWindow visibleOnAllWorkspaces>`](window-api/sk-window-visible-on-all-workspaces.md) | Partial | macOS, Linux | 0.6.0 |  |
| [`<SkWindow trafficLightPosition>`](window-api/sk-window-traffic-light-position.md) | Partial | macOS | 0.6.0 |  |
| [`<SkWindow>`](window-api/sk-window.md) | Partial | Windows, macOS, Linux | 0.2.0 | On macOS, `monitor` does nothing. On Linux, `taskbar` and `monitor` do nothing, `focusable` only keeps the window from being activated when it is shown, and `mapFromMain()` returns `null`. Each prop lists its other gaps, mostly under Wayland. |
| [`<SkWindow title>`](window-api/sk-window-title.md) | Supported | all | 0.2.0 |  |
| [`<SkWindow bounds>`](window-api/sk-window-bounds.md) | Partial | Windows, macOS, Linux | 0.2.0; macOS, Linux 0.3.0 | On Linux under Wayland, `x` and `y` are ignored: the compositor places the window. |
| [`<SkWindow chrome>`](window-api/sk-window-chrome.md) | Supported | all | 0.2.0 |  |
| [`<SkWindow backdrop>`](window-api/sk-window-backdrop.md) | Partial | Windows, macOS, Linux | 0.2.0 | On macOS, the three materials draw the same blur. On Linux, the three materials draw an opaque fill. |
| [`<SkWindow alwaysOnTop>`](window-api/sk-window-always-on-top.md) | Partial | Windows, macOS, Linux | 0.2.0; macOS, Linux 0.3.0 | On Linux under Wayland, it does nothing. |
| [`<SkWindow resizable>`](window-api/sk-window-resizable.md) | Supported | all | 0.2.0 |  |
| [`<SkWindow minWidth>`](window-api/sk-window-min-width.md) | Supported | all | 0.2.0 |  |
| [`<SkWindow minHeight>`](window-api/sk-window-min-height.md) | Supported | all | 0.2.0 |  |
| [`<SkWindow titleBarHeight>`](window-api/sk-window-title-bar-height.md) | Supported | all | 0.2.0 |  |
| [`<SkWindow activate>`](window-api/sk-window-activate.md) | Supported | all | 0.2.0 |  |
| [`<SkWindow visible>`](window-api/sk-window-visible.md) | Partial | Windows, macOS, Linux | 0.2.0; macOS, Linux 0.3.0 | On Linux under Wayland, a window cannot be hidden: `false` minimizes it, and a pop-out that starts hidden appears when it opens. |
| [`<SkWindow cover>`](window-api/sk-window-cover.md) | Partial | Windows, macOS, Linux | 0.2.0; macOS, Linux 0.3.0 | On macOS and Linux, each show sizes the window to the whole display it is on, but the window is not made borderless, and `monitor` is ignored. On Linux under Wayland, the window cannot be placed or sized to the display. |
| [`<SkWindow taskbar>`](window-api/sk-window-taskbar.md) | Partial | Windows, macOS | 0.2.0 | On Linux, it does nothing. |
| [`<SkWindow lowLatencySurface>`](window-api/sk-window-low-latency-surface.md) | Partial | macOS | 0.6.0 |  |
| [`<SkWindow fullResolution>`](window-api/sk-window-full-resolution.md) | Supported | all | 0.2.0 |  |
| [`<SkWindow ignoreMouseEvents>`](window-api/sk-window-ignore-mouse-events.md) | Partial | Windows, macOS, Linux | 0.2.0; macOS, Linux 0.3.0 | On Linux it works under Wayland. |
| [`<SkWindow focusable>`](window-api/sk-window-focusable.md) | Partial | Windows, macOS, Linux | 0.2.0 | On Linux, it only keeps the pop-out from being activated when it is shown; a click still activates it. |
| [`<SkWindow contentProtection>`](window-api/sk-window-content-protection.md) | Partial | Windows, macOS | 0.2.0; macOS 0.3.0 | On Linux, it does nothing. |
| [`<SkWindow monitor>`](window-api/sk-window-monitor.md) | Partial | Windows | 0.2.0 | On macOS and Linux, it does nothing. |
| [`<SkWindow @open>`](window-api/sk-window-event-open.md) | Supported | all | 0.2.0 |  |
| [`<SkWindow @close>`](window-api/sk-window-event-close.md) | Supported | all | 0.2.0 |  |
| [`<SkWindow @error>`](window-api/sk-window-event-error.md) | Supported | all | 0.2.0 |  |
| [`<SkWindow @focus>`](window-api/sk-window-event-focus.md) | Supported | all | 0.2.0 |  |
| [`<SkWindow @blur>`](window-api/sk-window-event-blur.md) | Supported | all | 0.2.0 |  |
| [`<SkWindow @resize>`](window-api/sk-window-event-resize.md) | Supported | all | 0.2.0 |  |
| [`<SkWindow @show>`](window-api/sk-window-event-show.md) | Supported | all | 0.2.0; macOS, Linux 0.3.0 |  |
| [`<SkWindow @hide>`](window-api/sk-window-event-hide.md) | Supported | all | 0.2.0; macOS, Linux 0.3.0 |  |
| [`<SkWindow> el`](window-api/sk-window-el.md) | Supported | all | 0.2.0 |  |
| [`<SkWindow> windowId`](window-api/sk-window-window-id.md) | Supported | all | 0.2.0 |  |
| [`<SkWindow> width`](window-api/sk-window-width.md) | Supported | all | 0.2.0 |  |
| [`<SkWindow> height`](window-api/sk-window-height.md) | Supported | all | 0.2.0 |  |
| [`<SkWindow> scale`](window-api/sk-window-scale.md) | Supported | all | 0.2.0 |  |
| [`<SkWindow> mapFromMain()`](window-api/sk-window-map-from-main.md) | Partial | Windows, macOS | 0.2.0 | On Linux, it always returns `null`. |
| [`SK_WINDOW_CREATION_TIME_PROPS`](window-api/sk-window-creation-time-props.md) | Supported | all | 0.2.0 |  |
| [`window.open()`](window-api/window-open.md) | Not planned | all |  | Mount a `<SkWindow>` to show part of the app in a second window. |

## Taskbar and dock

The badge on the app icon is `navigator.setAppBadge()`, and the progress bar on it is [`appWindow.setProgressBar()`](window-api/set-progress-bar.md). `appWindow` has no overlay icon or skip-taskbar call; on Windows, `appWindow.hide()` removes the taskbar button with the window. The window and taskbar icon comes from `sk.config.json` at build time and cannot change at run time.

| Name | Status | Platforms | Since | Notes |
| --- | --- | --- | --- | --- |
| [`navigator.setAppBadge()`](window-api/set-app-badge.md) | Partial | Windows, macOS | 0.2.0 | On Linux, `navigator.setAppBadge` is `undefined`. |
| [`navigator.clearAppBadge()`](window-api/clear-app-badge.md) | Partial | Windows, macOS | 0.2.0 | On Linux, `navigator.clearAppBadge` is `undefined`. |
| [`appTray`](window-api/app-tray.md) | Partial | Windows, macOS | 0.2.0 | On Linux, `available` is `false` and `set()` throws `NotSupportedError`. |
| [`windows.icon`](window-api/config-windows-icon.md) | Partial | Windows, macOS | 0.2.0 | On Linux, the window's icon comes from the `.desktop` entry that matches the app's `id`. |
| [`macos.icon`](window-api/config-macos-icon.md) | Partial | macOS | 0.2.0 | It applies to macOS only; Windows uses `windows.icon`. |
| [`id`](window-api/config-id.md) | Partial | Windows, macOS, Linux | 0.2.0 | On Windows and macOS, it is only the launch identity; the window does not carry it. |
