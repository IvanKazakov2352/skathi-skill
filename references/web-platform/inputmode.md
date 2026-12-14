# inputmode

> Says what kind of text a field takes, which picks the touch keyboard's layout.

Source: https://skathi.land/web-platform/inputmode/

- Kind: Feature (DOM and events)
- Status in Skathi: Partial since 0.2.0
- Platforms: Windows: partial, macOS: not planned, Linux: partial
- MDN: https://developer.mozilla.org/docs/Web/HTML/Reference/Global_attributes/inputmode

## Behavior

- On `<input>`, `<textarea>` and `<sk-editor>`. `text`, `decimal`, `numeric`, `tel`, `search`, `email` and `url` set the Windows touch keyboard's layout through the window's input scope (`IS_NUMBER`, `IS_DIGITS`, `IS_TELEPHONE_FULLTELEPHONENUMBER`, `IS_SEARCH`, `IS_EMAIL_SMTPEMAILADDRESS`, `IS_URL`), as Chrome does on Windows.
- On Linux under Wayland, the field's kind goes to the compositor's input method as the text-input-v3 content purpose: `decimal` is `number`, `numeric` `digits`, `tel` `phone`, `email` and `url` themselves, the rest `normal`; `inputmode` wins over the `type`'s, `inputmode="text"` included, and `password` is `password`, or `pin` with `inputmode="numeric"`, hidden and sensitive. `spellcheck` becomes its completion and spellcheck hints, `autocorrect` spellcheck, `autocapitalize` its casing hint except in url, email and password fields, and a `<textarea>` is multiline. With text-input-v3 version 2, the compositor is told the page shows the composition in place, and `inputmode="none"` that the page brings its own on-screen input.
- The `<input type>` adds its own scope, as in Chrome: `number`, `tel`, `search`, `email`, `url`, and `IS_PRIVATE` for `password`. `type="password" inputmode="numeric"` gets `IS_PRIVATE` and `IS_DIGITS`.
- The scopes are set on every Windows machine, with or without a touch screen. Microsoft's Chinese, Japanese and Korean IMEs switch to direct input in an email, URL, number, telephone or password field, as in Chrome; the window goes back to `IS_DEFAULT` when focus leaves the field.
- `inputmode="none"` keeps the touch keyboard away when the field is tapped, and puts it away when focus moves into the field or the attribute is set on the focused field.
- `search` also makes the confirm key a Search key unless `enterkeyhint` says otherwise. A value HTML does not define is ignored with an advisory.

## Limitations

- Which layouts the touch keyboard actually offers for each scope is up to Windows.
- Which layouts a Linux on-screen keyboard offers is up to it. X11 gets none of this.
- macOS has no touch keyboard, so the attribute changes nothing there.

## Related

- [VirtualKeyboard API](virtual-keyboard.md)
- [TouchEvent](touch-event.md)
