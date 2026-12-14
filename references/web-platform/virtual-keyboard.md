# VirtualKeyboard API

> Shows and hides the on-screen keyboard and reports where it covers the window.

Source: https://skathi.land/web-platform/virtual-keyboard/

- Kind: API (System integration)
- Status in Skathi: Partial since 0.2.0
- Platforms: Windows: partial, macOS: not planned, Linux: partial
- Experimental on the web.
- MDN: https://developer.mozilla.org/docs/Web/API/Navigator/virtualKeyboard

## Behavior

- On Linux under Wayland, the compositor raises its on-screen keyboard for a focused text field through text-input-v3, deciding for itself whether to (GNOME, for one, only after touch input). A tap that asks for the keyboard, or `show()`, sends the compositor's `show_input_panel` where it offers text-input-v3 version 2, and otherwise enables text input again, the signal a version 1 compositor goes by, also right after the tap focused the field; `hide()` and `inputmode="none"` send `hide_input_panel` with version 2. Focus leaving editable content disables text input, which puts the keyboard away; while the keyboard is up that waits 300 ms, so focus passing through a button keeps it. Composition with a physical keyboard's input method is never reset for a show. A seat with a touch screen and no keyboard works the same: the window counts as active while the compositor says it is.
- On Windows, tapping a text field with a finger or pen brings up the touch keyboard, and focus leaving editable content puts it away, as in Chrome. A mouse click or a script's `focus()` alone does not bring it up. A tap whose `touchend` is cancelled brings it up only when the tap moved the focus into the field, so focus and keyboard agree. A pen held down for longer than a finger's long press is not a tap. The fields are `<textarea>`, `<sk-editor>` and every `<input>` type typed into, unknown types included, not read-only or disabled.
- Windows decides whether the keyboard appears: by default not while a hardware keyboard is attached, following the user's touch keyboard setting. The host asks through the window's `InputPane` (`TryShow`, `TryHide`) and never steals focus. Show and hide calls are spaced 300 ms apart and the last one wins, as in Chrome; a hide waits that long, so a focus change that lands on a field again keeps the keyboard up.
- With `virtualkeyboardpolicy="manual"` on the field, a tap does not bring it up: `navigator.virtualKeyboard.show()` and `hide()` do, while that field has focus. With pop-out windows, each window acts on the call for its own focused field. `show()` works once the user has interacted with the page (`navigator.userActivation.hasBeenActive`), as in Chrome.
- While the keyboard covers the focused field, the field is scrolled into the part of its scroll containers above the keyboard.
- With `overlaysContent = true`, nothing is scrolled for you: `boundingRect` is the keyboard's rectangle in window CSS px, and `geometrychange` fires on `navigator.virtualKeyboard` when it changes. With `overlaysContent` false, `boundingRect` is all zeros and no `geometrychange` fires, as in Chrome.

## Limitations

- Needs Windows 10 version 1803 or later, as in Chrome; on earlier versions the keyboard is not raised for you.
- Under Wayland, `boundingRect` stays all zeros and no `geometrychange` fires: no protocol tells an app where the on-screen keyboard is. With a version 1 compositor, `hide()` and `inputmode="none"` cannot put a keyboard away. Not tried with a compositor's keyboard yet; X11 has none of this.
- Only a keyboard docked at the bottom of the window is reported; a floating one covers nothing as far as the page is told, which is what Windows reports for it.
- The window does not shrink while the keyboard is up: a field nothing can scroll stays under it. Lay the page out from `boundingRect` with `overlaysContent` for that.
- `env(keyboard-inset-*)` is not supported.
- macOS has no touch keyboard: the object exists and does nothing.

## Related

- [inputmode](inputmode.md)
- [TouchEvent](touch-event.md)
