# pointerrawupdate

> Fires for every pointer reading, ahead of the frame's `pointermove`.

Source: https://skathi.land/web-platform/pointerrawupdate/

- Kind: Event (DOM and events)
- Status in Skathi: Not planned
- Platforms: Windows: not planned, macOS: not planned, Linux: not planned
- MDN: https://developer.mozilla.org/docs/Web/API/Element/pointerrawupdate_event

## Behavior

- Skathi delivers pointer input once per frame and draws once per frame, so handling each reading as it arrives would not show it any sooner.

## Instead

Read every reading since the last frame, each with its own `timeStamp`, from `getCoalescedEvents()` on `pointermove`.

## Related

- [PointerEvent.getCoalescedEvents()](pointer-event-get-coalesced-events.md)
