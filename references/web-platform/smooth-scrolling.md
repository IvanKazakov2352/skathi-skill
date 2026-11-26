# Smooth scrolling

> Animates a scroll to its destination instead of jumping.

Source: https://skathi.land/web-platform/smooth-scrolling/

- Kind: Feature (DOM and events)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- MDN: https://developer.mozilla.org/docs/Web/API/Element/scrollTo

## Behavior

- `scrollTo`, `scrollBy`, `scrollIntoView` and `scrollTop`/`scrollLeft` scroll smoothly.

## Examples

### Scroll a chat to its newest message

Called right after a message is added from a key handler, `scrollHeight` is a frame old; the frame callback reads the new one.

```ts
export function scrollToNewest(chat: HTMLElement) {
  requestAnimationFrame(() => {
    chat.scrollTo({ top: chat.scrollHeight, behavior: "smooth" });
  });
}
```

### Animate every scroll of a container from CSS

```css
.settings-page {
  overflow-y: auto;
  scroll-behavior: smooth;
}
```

## Edge cases

- `scrollTop` read right after a smooth `scrollTo` still returns the starting position; it changes as the scroll runs.
- A smooth `scrollBy` during a smooth scroll adds to where the running scroll is going, not to where it is now.
- A target past either end is clamped, the same as a wheel scroll.
- The `scroll` event fires once, on the next frame.

## Related

- [scrollIntoView](scroll-into-view.md)
