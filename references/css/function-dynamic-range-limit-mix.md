# dynamic-range-limit-mix()

> Mixes `dynamic-range-limit` keywords by percentage.

Source: https://skathi.land/css/function-dynamic-range-limit-mix/

- Kind: Function (Color)
- Status in Skathi: Supported since 0.4.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Experimental on the web.
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Values/dynamic-range-limit-mix

## Behavior

- `dynamic-range-limit-mix(standard 30%, no-limit 70%)` takes two or more limits, each a keyword or another mix, with percentages that are normalized when they do not sum to 100%.
- The limits mix in stops of brightness: half `standard` and half `no-limit` on a display with four stops of headroom allows two.

## Related

- [dynamic-range-limit](dynamic-range-limit.md)
