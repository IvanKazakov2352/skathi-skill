# CSS coverage

> Supported CSS properties, layout, styling, and platform limitations in the native renderer.

Source: https://skathi.land/css/

What a Skathi app can use from CSS, what is coming, and what is not. Stylesheets are compiled by
lightningcss, laid out by taffy and painted natively; there is no browser engine underneath. Most
unsupported declarations print an advisory while the app runs (`sk dev`, devtools); the few that are
accepted and ignored without one say so on their page.

Every property, selector, at-rule, function and unit has its own page: the support on Windows, macOS and
Linux, the release it arrived in, how it differs from a browser, and a link to MDN for the standard
behavior.

## Stylesheets

| Name | Status | Platforms | Since | Notes |
| --- | --- | --- | --- | --- |
| [``<style>` blocks and global stylesheets`](css/feature-style-blocks.md) | Supported | all | 0.2.0 |  |
| [`Scoped styles (`<style scoped>`)`](css/feature-scoped-styles.md) | Supported | all | 0.2.0 |  |
| [``v-bind()` in `<style>``](css/feature-v-bind-in-css.md) | Supported | all | 0.2.0 |  |
| [`Inline styles and `element.style``](css/feature-inline-style.md) | Supported | all | 0.2.0 |  |
| [`Cascade: `!important`, specificity, source order`](css/feature-cascade.md) | Supported | all | 0.2.0 |  |
| [`CSS nesting`](css/feature-css-nesting.md) | Planned | all |  | Nested rules are dropped without an advisory. Write the rules flat. |
| [`CSS modules (`<style module>`)`](css/feature-css-modules.md) | Planned | all |  | `useCssModule()` returns `{}`. |
| [`Preprocessors (`<style lang="scss">`, `less`, `stylus`)`](css/feature-preprocessors.md) | Partial | all | 0.7.0 | The native hot-reload builder and projects without a Vite config read the block as plain CSS. Import precompiled CSS when sharing styles with the hot-reload builder. |
| [`Tailwind CSS 3.4`](css/feature-tailwind-3.md) | Supported | all | 0.2.0 |  |
| [`Tailwind CSS 4`](css/feature-tailwind-4.md) | Planned | all |  | The built-in Tailwind compiler requires version 3. Cascade layers emitted by version 4 are dropped by the renderer. Use Tailwind CSS 3.4. |

## Box model and sizing

| Name | Status | Platforms | Since | Notes |
| --- | --- | --- | --- | --- |
| [`width`](css/width.md) | Partial | all | 0.2.0 |  |
| [`height`](css/height.md) | Partial | all | 0.2.0 |  |
| [`min-width`](css/min-width.md) | Partial | all | 0.2.0 |  |
| [`min-height`](css/min-height.md) | Partial | all | 0.2.0 |  |
| [`max-width`](css/max-width.md) | Partial | all | 0.2.0 |  |
| [`max-height`](css/max-height.md) | Partial | all | 0.2.0 |  |
| [`box-sizing`](css/box-sizing.md) | Partial | all | 0.2.0 |  |
| [`aspect-ratio`](css/aspect-ratio.md) | Supported | all | 0.2.0 |  |
| [`inline-size`](css/inline-size.md) | Partial | all | 0.4.0 |  |
| [`block-size`](css/block-size.md) | Partial | all | 0.4.0 |  |
| [`min-inline-size`](css/min-inline-size.md) | Partial | all | 0.4.0 |  |
| [`max-inline-size`](css/max-inline-size.md) | Partial | all | 0.4.0 |  |
| [`min-block-size`](css/min-block-size.md) | Partial | all | 0.4.0 |  |
| [`max-block-size`](css/max-block-size.md) | Partial | all | 0.4.0 |  |
| [`overflow`](css/overflow.md) | Supported | all | 0.2.0 |  |
| [`overflow-x`](css/overflow-x.md) | Supported | all | 0.2.0 |  |
| [`overflow-y`](css/overflow-y.md) | Supported | all | 0.2.0 |  |
| [`overflow-clip-margin`](css/overflow-clip-margin.md) | Not planned | all |  |  |
| [`visibility`](css/visibility.md) | Supported | all | 0.2.0 | `collapse` behaves as `hidden`. A child with `visibility: visible` inside a `visibility: hidden` box stays hidden and takes no pointer events. |

## Layout

| Name | Status | Platforms | Since | Notes |
| --- | --- | --- | --- | --- |
| [`display`](css/display.md) | Partial | all | 0.2.0 |  |
| [`flex`](css/flex.md) | Supported | all | 0.2.0 | `flex-basis: content` and `flex-basis: min-content` are not supported. |
| [`flex-grow`](css/flex-grow.md) | Supported | all | 0.2.0 |  |
| [`flex-shrink`](css/flex-shrink.md) | Supported | all | 0.2.0 |  |
| [`flex-basis`](css/flex-basis.md) | Partial | all | 0.2.0 |  |
| [`flex-direction`](css/flex-direction.md) | Supported | all | 0.2.0 |  |
| [`flex-wrap`](css/flex-wrap.md) | Supported | all | 0.2.0 |  |
| [`flex-flow`](css/flex-flow.md) | Supported | all | 0.4.0 |  |
| [`order`](css/order.md) | Supported | all | 0.2.0 |  |
| [`align-items`](css/align-items.md) | Partial | all | 0.2.0 |  |
| [`align-self`](css/align-self.md) | Partial | all | 0.2.0 | `align-self: auto` and `align-self: normal` cannot undo an earlier value. |
| [`align-content`](css/align-content.md) | Partial | all | 0.2.0 |  |
| [`justify-content`](css/justify-content.md) | Partial | all | 0.2.0 |  |
| [`justify-items`](css/justify-items.md) | Supported | all | 0.2.0 |  |
| [`justify-self`](css/justify-self.md) | Supported | all | 0.2.0 | `auto` and `normal` compute to `stretch` instead of taking the container's `justify-items`. |
| [`place-items`](css/place-items.md) | Supported | all | 0.2.0 |  |
| [`place-content`](css/place-content.md) | Planned | all |  | Use the `align-*` / `justify-*` longhands. |
| [`place-self`](css/place-self.md) | Planned | all |  | Use the `align-*` / `justify-*` longhands. |
| [`gap`](css/gap.md) | Supported | all | 0.2.0 | `normal` changes nothing, so it cannot undo an earlier gap; write `0`. |
| [`row-gap`](css/row-gap.md) | Supported | all | 0.2.0 | `normal` changes nothing, so it cannot undo an earlier gap; write `0`. |
| [`column-gap`](css/column-gap.md) | Supported | all | 0.2.0 | `normal` changes nothing, so it cannot undo an earlier gap; write `0`. |
| [`grid-template-columns`](css/grid-template-columns.md) | Partial | all | 0.2.0 | `none` cannot undo an earlier track list. |
| [`grid-template-rows`](css/grid-template-rows.md) | Partial | all | 0.2.0 | `none` cannot undo an earlier track list. |
| [`grid-column`](css/grid-column.md) | Partial | all | 0.2.0 |  |
| [`grid-row`](css/grid-row.md) | Partial | all | 0.2.0 |  |
| [`grid-area`](css/grid-area.md) | Partial | all | 0.2.0 |  |
| [`grid-template-areas`](css/grid-template-areas.md) | Not planned | all |  | Place items by line number. |
| [`grid`](css/grid.md) | Not planned | all |  | Use the longhands. |
| [`grid-template`](css/grid-template.md) | Not planned | all |  | Use the longhands. |
| [`grid-auto-flow`](css/grid-auto-flow.md) | Supported | all | 0.2.0 |  |
| [`grid-auto-rows`](css/grid-auto-rows.md) | Supported | all | 0.2.0 |  |
| [`grid-auto-columns`](css/grid-auto-columns.md) | Supported | all | 0.2.0 |  |
| [`position`](css/position.md) | Partial | all | 0.2.0 | Under an ancestor with a `transform` that sits between a `sticky` box and its scroll container, the box is held against the untransformed edges. |
| [`top`](css/top.md) | Supported | all | 0.2.0 |  |
| [`right`](css/right.md) | Supported | all | 0.2.0 |  |
| [`bottom`](css/bottom.md) | Supported | all | 0.2.0 |  |
| [`left`](css/left.md) | Supported | all | 0.2.0 |  |
| [`inset`](css/inset.md) | Supported | all | 0.2.0 |  |
| [`z-index`](css/z-index.md) | Supported | all | 0.2.0 |  |
| [`float`](css/float.md) | Not planned | all |  | Use flex or grid. |
| [`clear`](css/clear.md) | Not planned | all |  | Use flex or grid. |
| [`columns`](css/columns.md) | Not planned | all |  | Use grid. |
| [`column-count`](css/column-count.md) | Not planned | all |  | Use grid. |
| [`column-width`](css/column-width.md) | Not planned | all |  | Use grid. |
| [`column-rule`](css/column-rule.md) | Not planned | all |  | Use grid. |
| [`break-before`](css/break-before.md) | Not planned | all |  |  |
| [`break-after`](css/break-after.md) | Not planned | all |  |  |
| [`break-inside`](css/break-inside.md) | Not planned | all |  |  |
| [`border-collapse`](css/border-collapse.md) | Not planned | all |  |  |
| [`border-spacing`](css/border-spacing.md) | Not planned | all |  |  |
| [`table-layout`](css/table-layout.md) | Not planned | all |  |  |
| [`anchor-name`](css/anchor-name.md) | Not planned | all |  | Position from script with `getBoundingClientRect()`. |
| [`position-anchor`](css/position-anchor.md) | Not planned | all |  | Position from script with `getBoundingClientRect()`. |
| [`anchor()`](css/function-anchor.md) | Not planned | all |  | Position from script with `getBoundingClientRect()`. |

## Spacing and logical properties

| Name | Status | Platforms | Since | Notes |
| --- | --- | --- | --- | --- |
| [`margin`](css/margin.md) | Supported | all | 0.2.0 |  |
| [`padding`](css/padding.md) | Supported | all | 0.2.0 |  |
| [`margin-inline`](css/margin-inline.md) | Supported | all | 0.2.0 |  |
| [`margin-block`](css/margin-block.md) | Supported | all | 0.2.0 |  |
| [`padding-inline`](css/padding-inline.md) | Supported | all | 0.2.0 |  |
| [`padding-block`](css/padding-block.md) | Supported | all | 0.2.0 |  |
| [`inset-inline`](css/inset-inline.md) | Supported | all | 0.2.0 |  |
| [`inset-block`](css/inset-block.md) | Supported | all | 0.2.0 |  |
| [`border-inline`](css/border-inline.md) | Planned | all |  | Use the physical sides. |
| [`border-block`](css/border-block.md) | Planned | all |  | Use the physical sides. |
| [`border-start-start-radius`](css/border-start-start-radius.md) | Planned | all |  | Use the physical sides. |

## Typography and text

| Name | Status | Platforms | Since | Notes |
| --- | --- | --- | --- | --- |
| [`font-family`](css/font-family.md) | Partial | all | 0.2.0 |  |
| [`font-size`](css/font-size.md) | Supported | all | 0.2.0 |  |
| [`font-weight`](css/font-weight.md) | Supported | all | 0.2.0 | `lighter` gives 100. |
| [`font-style`](css/font-style.md) | Supported | all | 0.2.0 |  |
| [`font`](css/font.md) | Supported | all | 0.2.0 |  |
| [`font-stretch`](css/font-stretch.md) | Supported | all | 0.2.0 |  |
| [`font-width`](css/font-width.md) | Supported | all | 0.2.0 |  |
| [`font-variant`](css/font-variant.md) | Partial | all | 0.2.0 | In app stylesheets, use `font-feature-settings: "smcp"` where the font has it. |
| [`font-variant-caps`](css/font-variant-caps.md) | Not planned | all |  | Use `font-feature-settings: "smcp"` where the font has it. |
| [`font-variant-numeric`](css/font-variant-numeric.md) | Supported | all | 0.2.0 |  |
| [`font-variant-ligatures`](css/font-variant-ligatures.md) | Supported | all | 0.2.0 |  |
| [`font-kerning`](css/font-kerning.md) | Supported | all | 0.2.0 |  |
| [`font-feature-settings`](css/font-feature-settings.md) | Supported | all | 0.2.0 |  |
| [`font-variation-settings`](css/font-variation-settings.md) | Supported | all | 0.2.0 |  |
| [`font-optical-sizing`](css/font-optical-sizing.md) | Partial | all | 0.2.0 | Always `auto`. |
| [`font-synthesis`](css/font-synthesis.md) | Not planned | all |  |  |
| [`font-size-adjust`](css/font-size-adjust.md) | Partial | all | 0.2.0 | `from-font` takes the first font of each element, so an element that inherits it with another `font-family` matches its own first font, not the number of the element that declared it. `getComputedStyle` returns that number for the element's own font. Text fields and `<sk-editor>` draw without it. |
| [`font-variant-east-asian`](css/font-variant-east-asian.md) | Not planned | all |  |  |
| [`line-height`](css/line-height.md) | Supported | all | 0.2.0 | Text fields and `<sk-editor>` keep the first font's `normal` height. Baseline alignment takes the first baseline of the text laid out on one line, so a first line that wraps before the fallback glyphs is aligned as if it held them. |
| [`line-metrics`](css/line-metrics.md) | Supported | all | 0.2.0 | The descender is never clipped, for every font and size. AppKit grows the box this way only for its system font up to 21pt, so a 26px system-font label is 31px here and 30 in AppKit, and Inter at 13px is 17px here and 16 in AppKit. |
| [`line-leading`](css/line-leading.md) | Supported | all | 0.2.0 |  |
| [`text-box`](css/text-box.md) | Partial | all | 0.7.0 | Uses the block text layout and font metrics supported by the longhands. |
| [`text-box-trim`](css/text-box-trim.md) | Partial | all | 0.7.0 | Applies to direct, plain block text, including plain button labels and badges. Mixed inline children, generated content, and trimming across nested boxes are outside this layout model. |
| [`text-box-edge`](css/text-box-edge.md) | Partial | all | 0.7.0 | Ideographic metrics and `line-fit-edge` are unavailable. |
| [`letter-spacing`](css/letter-spacing.md) | Supported | all | 0.2.0 | A percentage is not supported. |
| [`word-spacing`](css/word-spacing.md) | Supported | all | 0.2.0 | A percentage is not supported. |
| [`color`](css/color.md) | Supported | all | 0.2.0 |  |
| [`text-align`](css/text-align.md) | Partial | all | 0.2.0 |  |
| [`text-align-last`](css/text-align-last.md) | Not planned | all |  |  |
| [`text-justify`](css/text-justify.md) | Not planned | all |  |  |
| [`text-indent`](css/text-indent.md) | Partial | all | 0.2.0 | `padding-left` indents the whole block. |
| [`text-transform`](css/text-transform.md) | Supported | all | 0.2.0 |  |
| [`text-decoration`](css/text-decoration.md) | Partial | all | 0.2.0 | Underline and line-through are drawn; overline is not. A style such as `wavy` or a thickness written in the shorthand is ignored without an advisory; set `text-decoration-style` and `text-decoration-thickness` as longhands. |
| [`text-decoration-line`](css/text-decoration-line.md) | Partial | all | 0.2.0 | Underline and line-through are drawn; overline is not. |
| [`text-decoration-style`](css/text-decoration-style.md) | Partial | all | 0.2.0 |  |
| [`text-decoration-color`](css/text-decoration-color.md) | Supported | all | 0.2.0 |  |
| [`text-decoration-thickness`](css/text-decoration-thickness.md) | Supported | all | 0.2.0 |  |
| [`text-underline-offset`](css/text-underline-offset.md) | Supported | all | 0.2.0 |  |
| [`text-decoration-skip-ink`](css/text-decoration-skip-ink.md) | Partial | all | 0.2.0 | The underline is one unbroken line. |
| [`text-underline-position`](css/text-underline-position.md) | Not planned | all |  | The underline is one unbroken line. |
| [`text-shadow`](css/text-shadow.md) | Supported | all | 0.2.0 | A list of more than four shadows snaps instead of animating. |
| [`text-emphasis`](css/text-emphasis.md) | Not planned | all |  |  |
| [`white-space`](css/white-space.md) | Partial | all | 0.2.0 |  |
| [`white-space-collapse`](css/white-space-collapse.md) | Not planned | all |  | Use `white-space: nowrap` for no wrapping. |
| [`text-wrap`](css/text-wrap.md) | Not planned | all |  | Use `white-space: nowrap` for no wrapping. |
| [`text-wrap-mode`](css/text-wrap-mode.md) | Not planned | all |  | Use `white-space: nowrap` for no wrapping. |
| [`text-wrap-style`](css/text-wrap-style.md) | Not planned | all |  | Use `white-space: nowrap` for no wrapping. |
| [`word-break`](css/word-break.md) | Supported | all | 0.2.0 |  |
| [`overflow-wrap`](css/overflow-wrap.md) | Supported | all | 0.2.0 |  |
| [`line-break`](css/line-break.md) | Not planned | all |  |  |
| [`hyphenate-character`](css/hyphenate-character.md) | Not planned | all |  |  |
| [`hyphens`](css/hyphens.md) | Partial | all | 0.2.0 | Breaks only at soft hyphens (`&shy;`): there is no dictionary. |
| [`text-overflow`](css/text-overflow.md) | Partial | all | 0.2.0 |  |
| [`line-clamp`](css/line-clamp.md) | Partial | all | 0.2.0 | No ellipsis is drawn unless `text-overflow: ellipsis` is set too. `none` and `0` print an advisory and cannot undo an earlier clamp; put the clamp on a class and remove the class instead. |
| [`vertical-align`](css/vertical-align.md) | Partial | all | 0.2.0 | A line of mixed inline content is a wrapping row of boxes: text wraps inside each element, not across elements, so a shifted `<span>` that wraps moves all its lines together. A box's baseline is its first line's; an `inline-block` with several lines aligns by its first, not its last. A `bottom` box taller than its line puts the line's text at the top, not the bottom. Table cells: there is no table layout. |
| [`tab-size`](css/tab-size.md) | Supported | all | 0.8.0 | In wrapped text, tab stops are measured from the start of the hard line, not of each wrapped row. |
| [`-webkit-text-fill-color`](css/webkit-text-fill-color.md) | Supported | all | 0.2.0 |  |
| [`-webkit-text-stroke`](css/webkit-text-stroke.md) | Not planned | all |  |  |
| [`direction`](css/direction.md) | Not planned | all |  | Left-to-right, horizontal text only. |
| [`unicode-bidi`](css/unicode-bidi.md) | Not planned | all |  | Left-to-right, horizontal text only. |
| [`writing-mode`](css/writing-mode.md) | Partial | all | 0.2.0 | App layout uses horizontal writing. |
| [`text-orientation`](css/text-orientation.md) | Not planned | all |  | Left-to-right, horizontal text only. |
| [`text-rendering`](css/text-rendering.md) | Partial | all | 0.2.0 | App text uses the platform's text rendering. |
| [`font-smoothing`](css/font-smoothing.md) | Partial | all | 0.2.0 | Text in a box drawn through its own layer, such as one with `clip-path`, a colour `filter` or a view transition snapshot, draws grayscale. |
| [`font-dilation`](css/font-dilation.md) | Supported | Windows, Linux | 0.2.0 | On macOS it changes nothing: CoreGraphics already thickens each glyph by its colour, in the same five steps of luminance, and the result is blended as is. On Linux, under `"optimized"`, it is built into the renderer but has not been checked on a Linux display. |
| [`quotes`](css/quotes.md) | Not planned | all |  |  |
| [`initial-letter`](css/initial-letter.md) | Not planned | all |  |  |
| [`ruby-position`](css/ruby-position.md) | Not planned | all |  |  |
| [`ruby-align`](css/ruby-align.md) | Not planned | all |  |  |

## Color

| Name | Status | Platforms | Since | Notes |
| --- | --- | --- | --- | --- |
| [`Named colors`](css/named-colors.md) | Supported | all | 0.2.0 |  |
| [`Hex colors`](css/hex-colors.md) | Supported | all | 0.2.0 |  |
| [`rgb()`](css/function-rgb.md) | Supported | all | 0.2.0 |  |
| [`hsl()`](css/function-hsl.md) | Supported | all | 0.2.0 |  |
| [`transparent`](css/keyword-transparent.md) | Supported | all | 0.2.0 |  |
| [`currentColor`](css/keyword-currentcolor.md) | Partial | all | 0.2.0 | Not supported inside `box-shadow`. |
| [`hwb()`](css/function-hwb.md) | Supported | all | 0.2.0 |  |
| [`lab()`](css/function-lab.md) | Supported | all | 0.2.0 |  |
| [`lch()`](css/function-lch.md) | Supported | all | 0.2.0 |  |
| [`oklab()`](css/function-oklab.md) | Supported | all | 0.2.0 |  |
| [`oklch()`](css/function-oklch.md) | Supported | all | 0.2.0 |  |
| [`color()`](css/function-color.md) | Supported | all | 0.2.0 |  |
| [`color-mix()`](css/function-color-mix.md) | Supported | all | 0.2.0 |  |
| [`Relative colors`](css/feature-relative-colors.md) | Supported | all | 0.2.0 |  |
| [`light-dark()`](css/function-light-dark.md) | Supported | all | 0.4.0 | In `@keyframes`, the light color is used. |
| [`System colors`](css/system-colors.md) | Not planned | all |  |  |
| [`color-scheme`](css/color-scheme.md) | Supported | all | 0.4.0 | Scrollbars and text inputs take their colors from the text color, not from the scheme. The window's background and title bar follow `appWindow.theme`, not `color-scheme`. |
| [`forced-color-adjust`](css/forced-color-adjust.md) | Not planned | all |  |  |
| [`print-color-adjust`](css/print-color-adjust.md) | Not planned | all |  |  |
| [`dynamic-range-limit`](css/dynamic-range-limit.md) | Partial | all | 0.4.0 | It has no effect on `<video>` and images, which are SDR. Inline SVG is rasterized in 8 bits and stays at SDR white, its shapes and paths included, unless every shape in it is painted with `currentColor`. Polychrome sprites and shader effects stay at SDR white too. Bounded by the window's live headroom but not by the element's limit: colors passed to a shader effect as parameters, a `filter` that brightens (`brightness(4)` lifts an SDR subtree after the limit), a snapshot of content painted under another element's limit (such as a view transition's), and the middle of an Oklab gradient between two stops within the limit, which can pass it. For page colors a `dynamic-range-limit-mix()` resolves against the most the display can show; for `<sk-surface>` frames, against its current headroom. Linux windows draw SDR, so there only a surface's producer acts on it. Transitions and animations of it snap to the end value. |
| [`dynamic-range-limit-mix()`](css/function-dynamic-range-limit-mix.md) | Supported | all | 0.4.0 |  |

## Backgrounds and borders

| Name | Status | Platforms | Since | Notes |
| --- | --- | --- | --- | --- |
| [`background-color`](css/background-color.md) | Supported | all | 0.2.0 |  |
| [`background`](css/background.md) | Supported | all | 0.2.0 |  |
| [`background-image`](css/background-image.md) | Partial | all | 0.2.0 | An animated GIF shows only its first frame. |
| [`linear-gradient()`](css/function-linear-gradient.md) | Supported | all | 0.2.0 | An `in <colorspace>` interpolation is not supported. |
| [`radial-gradient()`](css/function-radial-gradient.md) | Supported | all | 0.2.0 | An `in <colorspace>` interpolation is not supported. |
| [`conic-gradient()`](css/function-conic-gradient.md) | Supported | all | 0.2.0 | An `in <colorspace>` interpolation is not supported. |
| [`repeating-linear-gradient()`](css/function-repeating-linear-gradient.md) | Supported | all | 0.2.0 | An `in <colorspace>` interpolation is not supported. |
| [`repeating-radial-gradient()`](css/function-repeating-radial-gradient.md) | Supported | all | 0.2.0 | An `in <colorspace>` interpolation is not supported. |
| [`repeating-conic-gradient()`](css/function-repeating-conic-gradient.md) | Supported | all | 0.2.0 | An `in <colorspace>` interpolation is not supported. |
| [`image-set()`](css/function-image-set.md) | Not planned | all |  | Write one `url()` or a standard gradient. |
| [`cross-fade()`](css/function-cross-fade.md) | Not planned | all |  | Write one `url()` or a standard gradient. |
| [`element()`](css/function-element.md) | Not planned | all |  | Write one `url()` or a standard gradient. |
| [`-webkit-gradient()`](css/function-webkit-gradient.md) | Not planned | all |  | Write a standard gradient. |
| [`background-size`](css/background-size.md) | Supported | all | 0.2.0 |  |
| [`background-repeat`](css/background-repeat.md) | Partial | all | 0.2.0 |  |
| [`background-position`](css/background-position.md) | Partial | all | 0.2.0 | An offset from the right or bottom edge (`right 10px`) sits flush against that edge. Use `left` / `top` offsets or a percentage. |
| [`background-position-x`](css/background-position-x.md) | Partial | all | 0.2.0 | An offset from the right or bottom edge (`right 10px`) sits flush against that edge. Use `left` / `top` offsets or a percentage. |
| [`background-position-y`](css/background-position-y.md) | Partial | all | 0.2.0 | An offset from the right or bottom edge (`right 10px`) sits flush against that edge. Use `left` / `top` offsets or a percentage. |
| [`background-clip`](css/background-clip.md) | Partial | all | 0.2.0 | Only `text` is supported; with other values the background fills the padding box. |
| [`background-origin`](css/background-origin.md) | Not planned | all |  | The background fills the padding box. |
| [`background-attachment`](css/background-attachment.md) | Not planned | all |  | Ignored without an advisory. |
| [`background-blend-mode`](css/background-blend-mode.md) | Not planned | all |  |  |
| [`border`](css/border.md) | Supported | all | 0.2.0 |  |
| [`border-width`](css/border-width.md) | Supported | all | 0.2.0 |  |
| [`border-color`](css/border-color.md) | Supported | all | 0.2.0 |  |
| [`border-style`](css/border-style.md) | Partial | all | 0.2.0 | All four sides share one line style: in `border-style: dashed solid` every side draws dashed, and across the side longhands the last one declared wins. |
| [`border-radius`](css/border-radius.md) | Partial | all | 0.2.0 | An elliptical corner is drawn as a circle of the smaller radius. Each corner is capped at half the box's shorter side, even when its neighboring corners are `0`. |
| [`corner-shape`](css/corner-shape.md) | Partial | all | 0.4.0 | Corners stay circular: an elliptical radius is drawn as a circle of the smaller radius, capped at half the box's shorter side. The cap also keeps opposite concave corners from overlapping. A blurred `box-shadow` around a shaped corner is approximated. It is exact for straight edges and round corners. Between `scoop` and `bevel` (`superellipse()` from -1 to 0), the inner border edge and the overflow clip approximate the curve with a superellipse. Dashed borders space their dashes along an estimated length of a shaped corner. `<img>`, `<video>` and other replaced content are clipped with the same shape at the padding box's radius. A `--shading` effect that draws its element's content clips that content to round corners under a shaped `overflow` ancestor. The flow-relative longhands are mapped left-to-right, top-to-bottom. |
| [`border-image`](css/border-image.md) | Not planned | all |  | For a gradient border, use `background` with `mask` (see Effects), or a wrapper with padding. |
| [`outline`](css/outline.md) | Supported | all | 0.2.0 | `dotted` draws dashed. |
| [`outline-width`](css/outline-width.md) | Supported | all | 0.2.0 | `dotted` draws dashed. |
| [`outline-color`](css/outline-color.md) | Supported | all | 0.2.0 | `dotted` draws dashed. |
| [`outline-style`](css/outline-style.md) | Supported | all | 0.2.0 | `dotted` draws dashed. |
| [`outline-offset`](css/outline-offset.md) | Supported | all | 0.2.0 | `dotted` draws dashed. |
| [`box-decoration-break`](css/box-decoration-break.md) | Not planned | all |  |  |

## Effects

| Name | Status | Platforms | Since | Notes |
| --- | --- | --- | --- | --- |
| [`box-shadow`](css/box-shadow.md) | Partial | all | 0.2.0 | `currentColor` is not supported inside `box-shadow`. A list of more than six shadows snaps instead of animating. |
| [`opacity`](css/opacity.md) | Supported | all | 0.2.0 |  |
| [`filter`](css/filter.md) | Partial | all | 0.2.0 | App stylesheets support `blur()`, `drop-shadow()` and a local `url(#id)` referencing an SVG `feColorMatrix`. Color filters on SVG shapes must be set inside the SVG. |
| [`backdrop-filter`](css/backdrop-filter.md) | Partial | all | 0.2.0 | Use `blur()` and `saturate()` alone or together in either order. Other functions are dropped. |
| [`mix-blend-mode`](css/mix-blend-mode.md) | Partial | all | 0.2.0 |  |
| [`isolation`](css/isolation.md) | Supported | all | 0.2.0 |  |
| [`clip-path`](css/clip-path.md) | Partial | all | 0.2.0 | App stylesheets cannot use a `url()` clip reference, `xywh()` or `rect()`. |
| [`clip`](css/clip.md) | Partial | all | 0.2.0 | Only the empty `rect()` of the visually-hidden idiom works. |
| [`mask`](css/mask.md) | Partial | all | 0.2.0 | SVG and raster `url()` images and gradients work. `url(#id)` references are not applied. A `position: fixed` descendant is not masked. |
| [`mask-image`](css/mask-image.md) | Partial | all | 0.2.0 | SVG and raster `url()` images and gradients work. `url(#id)` references are not applied. A `position: fixed` descendant is not masked. |
| [`mask-position`](css/mask-position.md) | Partial | all | 0.2.0 | SVG and raster `url()` images and gradients work. `url(#id)` references are not applied. A `position: fixed` descendant is not masked. |
| [`mask-repeat`](css/mask-repeat.md) | Partial | all | 0.2.0 | SVG and raster `url()` images and gradients work. `url(#id)` references are not applied. A `position: fixed` descendant is not masked. |
| [`mask-size`](css/mask-size.md) | Partial | all | 0.2.0 | SVG and raster `url()` images and gradients work. `url(#id)` references are not applied. A `position: fixed` descendant is not masked. |
| [`mask-mode`](css/mask-mode.md) | Partial | all | 0.2.0 | One mode applies to all the layers. |
| [`mask-clip`](css/mask-clip.md) | Partial | all | 0.2.0 |  |
| [`mask-origin`](css/mask-origin.md) | Partial | all | 0.2.0 | Only `border-box` is supported. |
| [`mask-composite`](css/mask-composite.md) | Partial | all | 0.2.0 |  |
| [`mask-type`](css/mask-type.md) | Partial | all | 0.2.0 |  |
| [`mask-border`](css/mask-border.md) | Not planned | all |  |  |
| [`-webkit-mask`](css/webkit-mask.md) | Not planned | all |  | Dropped with an advisory. Use the unprefixed property. |
| [`-webkit-box-reflect`](css/webkit-box-reflect.md) | Not planned | all |  |  |
| [`effect-quality`](css/effect-quality.md) | Supported | all | 0.7.0 |  |
| [`--shading`](css/shading.md) | Supported | all | 0.2.0 |  |

## Transforms

| Name | Status | Platforms | Since | Notes |
| --- | --- | --- | --- | --- |
| [`transform`](css/transform.md) | Partial | all | 0.2.0 |  |
| [`transform-origin`](css/transform-origin.md) | Partial | all | 0.2.0 | A keyword with an offset and `calc()` are not supported. |
| [`perspective`](css/perspective.md) | Planned | all |  |  |
| [`transform-style`](css/transform-style.md) | Planned | all |  |  |
| [`backface-visibility`](css/backface-visibility.md) | Planned | all |  |  |
| [`perspective-origin`](css/perspective-origin.md) | Planned | all |  |  |
| [`translate`](css/translate.md) | Partial | all | 0.7.0 | Supports X and Y offsets. A nonzero Z offset is unsupported. |
| [`rotate`](css/rotate.md) | Partial | all | 0.7.0 | Supports rotation around the Z axis. |
| [`scale`](css/scale.md) | Planned | all |  | Use `transform`. |
| [`transform-box`](css/transform-box.md) | Not planned | all |  |  |
| [`offset-path`](css/offset-path.md) | Not planned | all |  |  |

## Transitions and animations

These properties animate (transitions, `@keyframes`, `element.animate()`): `opacity`, `color`, `background-color`, `border-color`, `text-decoration-color`, `text-shadow`, `box-shadow`, `fill`, `stroke`, `width`, `height`, `min-*`, `max-*`, `padding-*`, `margin-*`, the `border-*-radius` corners, `corner-shape` and its corners, `border-*-width`, `row-gap`, `column-gap`, `font-size`, `object-position`, `aspect-ratio`, `transform` and `--shading`. `@property` custom properties with the `<percentage>` syntax animate in `@keyframes` only. `overflow` animates discretely in `@keyframes` and `element.animate()`. Any other property snaps to its end value.

| Name | Status | Platforms | Since | Notes |
| --- | --- | --- | --- | --- |
| [`transition`](css/transition.md) | Partial | all | 0.2.0 |  |
| [`transition-property`](css/transition-property.md) | Supported | all | 0.2.0 |  |
| [`transition-duration`](css/transition-duration.md) | Supported | all | 0.2.0 |  |
| [`transition-timing-function`](css/transition-timing-function.md) | Partial | all | 0.2.0 |  |
| [`transition-delay`](css/transition-delay.md) | Supported | all | 0.2.0 |  |
| [`transition-behavior`](css/transition-behavior.md) | Partial | all | 0.7.0 | Discrete transitions cover `display`, `content-visibility`, keyword `cursor`, `flex-flow`, and `overflow`. |
| [`interpolate-size`](css/interpolate-size.md) | Supported | all | 0.4.0 | Only `auto` interpolates: `min-content`, `max-content` and `fit-content` are not sizes Skathi applies. |
| [`animation`](css/animation.md) | Supported | all | 0.2.0 |  |
| [`animation-name`](css/animation-name.md) | Supported | all | 0.2.0 |  |
| [`animation-duration`](css/animation-duration.md) | Supported | all | 0.2.0 |  |
| [`animation-timing-function`](css/animation-timing-function.md) | Partial | all | 0.2.0 |  |
| [`animation-iteration-count`](css/animation-iteration-count.md) | Supported | all | 0.2.0 |  |
| [`animation-direction`](css/animation-direction.md) | Supported | all | 0.2.0 |  |
| [`animation-fill-mode`](css/animation-fill-mode.md) | Supported | all | 0.2.0 |  |
| [`animation-play-state`](css/animation-play-state.md) | Supported | all | 0.2.0 |  |
| [`animation-delay`](css/animation-delay.md) | Supported | all | 0.2.0 |  |
| [`animation-timeline`](css/animation-timeline.md) | Not planned | all |  | Animations run on the document timeline. |
| [`animation-range`](css/animation-range.md) | Not planned | all |  | Animations run on the document timeline. |
| [`animation-composition`](css/animation-composition.md) | Not planned | all |  |  |
| [`Easing functions`](css/easing-functions.md) | Partial | all | 0.2.0 |  |
| [`Web Animations (`element.animate()`)`](css/feature-web-animations.md) | Supported | all | 0.2.0 |  |
| [`View transitions`](css/feature-view-transitions.md) | Partial | all | 0.2.0 | Same-document view transitions only; `@view-transition` (cross-document) is not supported. |
| [`view-transition-name`](css/view-transition-name.md) | Partial | all | 0.2.0 | Same-document view transitions only. |
| [`view-transition-class`](css/view-transition-class.md) | Partial | all | 0.2.0 | Same-document view transitions only. |
| [`:active-view-transition`](css/pseudo-active-view-transition.md) | Supported | all | 0.2.0 |  |
| [`:active-view-transition-type()`](css/pseudo-active-view-transition-type.md) | Supported | all | 0.2.0 |  |
| [`::view-transition`](css/pseudo-view-transition.md) | Partial | all | 0.2.0 | Same-document view transitions only. |
| [`@view-transition`](css/at-view-transition.md) | Not planned | all |  |  |

## Scrolling

| Name | Status | Platforms | Since | Notes |
| --- | --- | --- | --- | --- |
| [`scrollbar-width`](css/scrollbar-width.md) | Supported | all | 0.2.0 |  |
| [`scrollbar-color`](css/scrollbar-color.md) | Supported | all | 0.2.0 |  |
| [`scrollbar-gutter`](css/scrollbar-gutter.md) | Not planned | all |  |  |
| [`::-webkit-scrollbar`](css/pseudo-webkit-scrollbar.md) | Not planned | all |  | Use `scrollbar-width` and `scrollbar-color`. |
| [`overscroll-behavior`](css/overscroll-behavior.md) | Supported | all | 0.2.0 |  |
| [`scroll-behavior`](css/scroll-behavior.md) | Supported | all | 0.2.0 |  |
| [`scroll-snap-type`](css/scroll-snap-type.md) | Supported | all | 0.4.0 | With `both`, each axis picks its snap position on its own, so the two can come from different elements. The `scrollsnapchange` and `scrollsnapchanging` events are not fired. |
| [`scroll-snap-align`](css/scroll-snap-align.md) | Supported | all | 0.4.0 |  |
| [`scroll-snap-stop`](css/scroll-snap-stop.md) | Supported | all | 0.4.0 |  |
| [`scroll-padding`](css/scroll-padding.md) | Supported | all | 0.4.0 |  |
| [`scroll-margin`](css/scroll-margin.md) | Supported | all | 0.4.0 |  |

## Interaction

| Name | Status | Platforms | Since | Notes |
| --- | --- | --- | --- | --- |
| [`haptic`](css/haptic.md) | Supported | Windows, macOS | 0.6.0 |  |
| [`haptic-trigger`](css/haptic-trigger.md) | Supported | Windows, macOS | 0.6.0 |  |
| [`haptic-effect`](css/haptic-effect.md) | Supported | Windows, macOS | 0.6.0 |  |
| [`haptic-intensity`](css/haptic-intensity.md) | Partial | Windows, macOS | 0.6.0 |  |
| [`haptic-target`](css/haptic-target.md) | Supported | Windows, macOS | 0.6.0 |  |
| [`haptic-min-interval`](css/haptic-min-interval.md) | Supported | Windows, macOS | 0.6.0 |  |
| [`haptic-sharpness`](css/haptic-sharpness.md) | Partial | Windows, macOS | 0.6.0 | AppKit and Windows SimpleHapticsController use preset waveforms. Their public pointing-device APIs expose no sharpness adjustment. |
| [`haptic-texture`](css/haptic-texture.md) | Supported | Windows | 0.6.0 |  |
| [`haptic-texture-intensity`](css/haptic-texture-intensity.md) | Partial | Windows | 0.6.0 |  |
| [`cursor`](css/cursor.md) | Partial | all | 0.2.0 |  |
| [`pointer-events`](css/pointer-events.md) | Partial | all | 0.2.0 |  |
| [`user-select`](css/user-select.md) | Partial | all | 0.2.0 |  |
| [`touch-action`](css/touch-action.md) | Partial | all | 0.2.0 | Touch input reaches the host on Windows and on Linux under Wayland; macOS has no touch input, and the trackpad and the wheel ignore `touch-action`. There is no double-tap zoom, so `manipulation` behaves as `auto`. It applies to non-replaced inline elements too, which the spec leaves out. |
| [`appearance`](css/appearance.md) | Supported | all | 0.2.0 |  |
| [`accent-color`](css/accent-color.md) | Partial | all | 0.2.0 | Range inputs, checkboxes and radio buttons read it; other controls keep their default color. |
| [`caret-color`](css/caret-color.md) | Not planned | all |  |  |
| [`caret-shape`](css/caret-shape.md) | Not planned | all |  |  |
| [`resize`](css/resize.md) | Partial | all | 0.2.0 | Build a drag handle with pointer events. |
| [`field-sizing`](css/field-sizing.md) | Partial | all | 0.7.0 | Applies to text-entry inputs, textareas, and the closed select control. Other input types keep their existing sizing. |
| [`interactivity`](css/interactivity.md) | Not planned | all |  |  |
| [`app-region`](css/app-region.md) | Supported | all | 0.2.0; macOS 0.3.0 |  |
| [`--window-control`](css/window-control.md) | Supported | all | 0.2.0; macOS 0.3.0 |  |

## SVG properties in CSS

App stylesheets use Skathi's cascade. An inline `<svg>` also has its own renderer, which reads presentation attributes, element styles and a `<style>` inside the SVG.

| Name | Status | Platforms | Since | Notes |
| --- | --- | --- | --- | --- |
| [`fill`](css/fill.md) | Supported | all | 0.2.0 | A `url(#…)` paint server from a CSS rule draws in `currentColor`. Not applied from a `:hover`, `:focus`, `:active` or ancestor-state rule, with an advisory; toggle a class, or use `fill: currentColor` and change `color` in the state rule. |
| [`stroke`](css/stroke.md) | Supported | all | 0.2.0 | A `url(#…)` paint server from a CSS rule draws in `currentColor`. Not applied from a `:hover`, `:focus`, `:active` or ancestor-state rule, with an advisory; toggle a class, or use `stroke: currentColor` and change `color` in the state rule. |
| [`stroke-width`](css/stroke-width.md) | Supported | all | 0.2.0 | Not applied from a `:hover`, `:focus`, `:active` or ancestor-state rule, with an advisory; toggle a class instead. |
| [`stroke-linecap`](css/stroke-linecap.md) | Supported | all | 0.2.0 | Not applied from a `:hover`, `:focus`, `:active` or ancestor-state rule, with an advisory; toggle a class instead. |
| [`stroke-linejoin`](css/stroke-linejoin.md) | Supported | all | 0.2.0 | Not applied from a `:hover`, `:focus`, `:active` or ancestor-state rule, with an advisory; toggle a class instead. |
| [`stroke-miterlimit`](css/stroke-miterlimit.md) | Supported | all | 0.2.0 | Not applied from a `:hover`, `:focus`, `:active` or ancestor-state rule, with an advisory; toggle a class instead. |
| [`stroke-dasharray`](css/stroke-dasharray.md) | Supported | all | 0.2.0 | Not applied from a `:hover`, `:focus`, `:active` or ancestor-state rule, with an advisory; toggle a class instead. |
| [`stroke-dashoffset`](css/stroke-dashoffset.md) | Supported | all | 0.2.0 | Not applied from a `:hover`, `:focus`, `:active` or ancestor-state rule, with an advisory; toggle a class instead. |
| [`fill-opacity`](css/fill-opacity.md) | Supported | all | 0.2.0 | Not applied from a `:hover`, `:focus`, `:active` or ancestor-state rule, with an advisory; toggle a class instead. |
| [`stroke-opacity`](css/stroke-opacity.md) | Supported | all | 0.2.0 | Not applied from a `:hover`, `:focus`, `:active` or ancestor-state rule, with an advisory; toggle a class instead. |
| [`fill-rule`](css/fill-rule.md) | Supported | all | 0.2.0 | Not applied from a `:hover`, `:focus`, `:active` or ancestor-state rule, with an advisory; toggle a class instead. |
| [`shape-rendering`](css/shape-rendering.md) | Supported | all | 0.2.0 | Not applied from a `:hover`, `:focus`, `:active` or ancestor-state rule, with an advisory; toggle a class instead. |
| [`stop-color`](css/stop-color.md) | Supported | all | 0.6.0 | Not applied from a `:hover`, `:focus`, `:active` or ancestor-state rule, with an advisory; toggle a class instead. |
| [`stop-opacity`](css/stop-opacity.md) | Supported | all | 0.6.0 | Not applied from a `:hover`, `:focus`, `:active` or ancestor-state rule, with an advisory; toggle a class instead. |
| [`x`](css/x.md) | Supported | all | 0.6.0 | Not applied from a `:hover`, `:focus`, `:active` or ancestor-state rule, with an advisory; toggle a class instead. |
| [`y`](css/y.md) | Supported | all | 0.6.0 | Not applied from a `:hover`, `:focus`, `:active` or ancestor-state rule, with an advisory; toggle a class instead. |
| [`cx`](css/cx.md) | Supported | all | 0.6.0 | Not applied from a `:hover`, `:focus`, `:active` or ancestor-state rule, with an advisory; toggle a class instead. |
| [`cy`](css/cy.md) | Supported | all | 0.6.0 | Not applied from a `:hover`, `:focus`, `:active` or ancestor-state rule, with an advisory; toggle a class instead. |
| [`r`](css/r.md) | Supported | all | 0.6.0 | Not applied from a `:hover`, `:focus`, `:active` or ancestor-state rule, with an advisory; toggle a class instead. |
| [`rx`](css/rx.md) | Supported | all | 0.6.0 | Not applied from a `:hover`, `:focus`, `:active` or ancestor-state rule, with an advisory; toggle a class instead. |
| [`ry`](css/ry.md) | Supported | all | 0.6.0 | Not applied from a `:hover`, `:focus`, `:active` or ancestor-state rule, with an advisory; toggle a class instead. |
| [`clip-rule`](css/clip-rule.md) | Partial | all | 0.2.0 |  |
| [`flood-color`](css/flood-color.md) | Partial | all | 0.2.0 |  |
| [`lighting-color`](css/lighting-color.md) | Partial | all | 0.2.0 |  |
| [`paint-order`](css/paint-order.md) | Partial | all | 0.2.0 |  |
| [`text-anchor`](css/text-anchor.md) | Partial | all | 0.2.0 |  |
| [`dominant-baseline`](css/dominant-baseline.md) | Partial | all | 0.2.0 |  |
| [`marker`](css/marker.md) | Partial | all | 0.2.0 | For presentation attributes, use `marker-start`, `marker-mid` and `marker-end` on the path. |
| [`d`](css/d.md) | Not planned | all |  | Set the SVG attribute with path data, such as `d="M0 0L10 10"`. |
| [`vector-effect`](css/vector-effect.md) | Not planned | all |  | The stroke scales with the shape even when `non-scaling-stroke` is set as an SVG attribute. |

## Containment and hints

| Name | Status | Platforms | Since | Notes |
| --- | --- | --- | --- | --- |
| [`contain`](css/contain.md) | Partial | all | 0.2.0 | `getComputedStyle()` reads `contain` as `none`. |
| [`will-change`](css/will-change.md) | Supported | all | 0.2.0 |  |
| [`container-type`](css/container-type.md) | Partial | all | 0.4.0 | Layout containment is not applied: a container still has a baseline and floats can cross it. |
| [`container-name`](css/container-name.md) | Supported | all | 0.4.0 |  |
| [`container`](css/container.md) | Supported | all | 0.4.0 |  |
| [`content-visibility`](css/content-visibility.md) | Partial | all | 0.7.0 | Automatic skipping and the native contents of replaced elements and dedicated controls are unsupported. |
| [`contain-intrinsic-size`](css/contain-intrinsic-size.md) | Not planned | all |  |  |

## Generated content and lists

| Name | Status | Platforms | Since | Notes |
| --- | --- | --- | --- | --- |
| [`::before`](css/pseudo-before.md) | Supported | all | 0.2.0 |  |
| [`::after`](css/pseudo-after.md) | Supported | all | 0.2.0 |  |
| [`content`](css/content.md) | Partial | all | 0.2.0 | Only a string `content` is supported. |
| [`counter-reset`](css/counter-reset.md) | Not planned | all |  |  |
| [`counter-increment`](css/counter-increment.md) | Not planned | all |  |  |
| [`counter-set`](css/counter-set.md) | Not planned | all |  |  |
| [`list-style-type`](css/list-style-type.md) | Partial | all | 0.2.0 | Markers are drawn on `<li>` only. |
| [`list-style-position`](css/list-style-position.md) | Supported | all | 0.2.0 |  |
| [`list-style`](css/list-style.md) | Supported | all | 0.2.0 |  |
| [`list-style-image`](css/list-style-image.md) | Partial | all | 0.2.0 | Use `::before { content: "…" }`. |
| [`::marker`](css/pseudo-marker.md) | Not planned | all |  | Use `::before { content: "…" }`. |
| [`object-fit`](css/object-fit.md) | Supported | all | 0.2.0 |  |
| [`object-position`](css/object-position.md) | Supported | all | 0.2.0 |  |
| [`image-rendering`](css/image-rendering.md) | Partial | all | 0.2.0 | App stylesheets cannot change the sampling of an `<img>`. |
| [`image-orientation`](css/image-orientation.md) | Not planned | all |  |  |

## Selectors

| Name | Status | Platforms | Since | Notes |
| --- | --- | --- | --- | --- |
| [`Type selector`](css/selector-type.md) | Supported | all | 0.2.0 |  |
| [`Class selector`](css/selector-class.md) | Supported | all | 0.2.0 |  |
| [`ID selector`](css/selector-id.md) | Supported | all | 0.2.0 |  |
| [`Universal selector (`*`)`](css/selector-universal.md) | Supported | all | 0.2.0 |  |
| [`Attribute selectors`](css/selector-attribute.md) | Supported | all | 0.2.0 |  |
| [`Descendant combinator`](css/selector-descendant.md) | Supported | all | 0.2.0 |  |
| [`Child combinator (`>`)`](css/selector-child.md) | Supported | all | 0.2.0 |  |
| [`Next-sibling combinator (`+`)`](css/selector-next-sibling.md) | Supported | all | 0.2.0 |  |
| [`Subsequent-sibling combinator (`~`)`](css/selector-subsequent-sibling.md) | Supported | all | 0.2.0 |  |
| [`:hover`](css/pseudo-hover.md) | Supported | all | 0.2.0 | Not supported inside `:not()`, `:is()`, `:where()` or `:has()`. |
| [`:active`](css/pseudo-active.md) | Supported | all | 0.2.0 | Not supported inside `:not()`, `:is()`, `:where()` or `:has()`. |
| [`:focus`](css/pseudo-focus.md) | Supported | all | 0.2.0 | Not supported inside `:not()`, `:is()`, `:where()` or `:has()`. |
| [`:focus-visible`](css/pseudo-focus-visible.md) | Supported | all | 0.2.0 | Not supported inside `:not()`, `:is()`, `:where()` or `:has()`. |
| [`:focus-within`](css/pseudo-focus-within.md) | Supported | all | 0.2.0 | Not supported inside `:not()`, `:is()`, `:where()` or `:has()`. |
| [`State on an ancestor compound`](css/selector-ancestor-state.md) | Supported | all | 0.2.0 | Only one ancestor per state. Not supported left of `+` or `~`. |
| [`:disabled`](css/pseudo-disabled.md) | Supported | all | 0.2.0 |  |
| [`:enabled`](css/pseudo-enabled.md) | Supported | all | 0.2.0 |  |
| [`:checked`](css/pseudo-checked.md) | Supported | all | 0.2.0 |  |
| [`:indeterminate`](css/pseudo-indeterminate.md) | Supported | all | 0.2.0 |  |
| [`:fullscreen`](css/pseudo-fullscreen.md) | Supported | all | 0.2.0 |  |
| [`:root`](css/pseudo-root.md) | Supported | all | 0.2.0 |  |
| [`:empty`](css/pseudo-empty.md) | Supported | all | 0.2.0 |  |
| [`:first-child`](css/pseudo-first-child.md) | Supported | all | 0.2.0 |  |
| [`:last-child`](css/pseudo-last-child.md) | Supported | all | 0.2.0 |  |
| [`:only-child`](css/pseudo-only-child.md) | Supported | all | 0.2.0 |  |
| [`:nth-last-child()`](css/pseudo-nth-last-child.md) | Supported | all | 0.2.0 |  |
| [`:nth-of-type()`](css/pseudo-nth-of-type.md) | Supported | all | 0.2.0 |  |
| [`:nth-last-of-type()`](css/pseudo-nth-last-of-type.md) | Supported | all | 0.2.0 |  |
| [`:first-of-type`](css/pseudo-first-of-type.md) | Supported | all | 0.2.0 |  |
| [`:last-of-type`](css/pseudo-last-of-type.md) | Supported | all | 0.2.0 |  |
| [`:only-of-type`](css/pseudo-only-of-type.md) | Supported | all | 0.2.0 |  |
| [`:nth-child()`](css/pseudo-nth-child.md) | Partial | all | 0.2.0 |  |
| [`:not()`](css/pseudo-not.md) | Supported | all | 0.2.0 |  |
| [`:is()`](css/pseudo-is.md) | Supported | all | 0.2.0 |  |
| [`:where()`](css/pseudo-where.md) | Supported | all | 0.2.0 |  |
| [`:has()`](css/pseudo-has.md) | Partial | all | 0.2.0 | `:has()` cannot be nested. A user-action state inside `:has()` is not supported. It does not work in `querySelector()`, `querySelectorAll()`, `matches()` or `closest()`: the query matches nothing and prints an advisory. Filter the results in script instead. |
| [`:scope`](css/pseudo-scope.md) | Supported | all | 0.2.0 |  |
| [`:placeholder-shown`](css/pseudo-placeholder-shown.md) | Not planned | all |  | Key the style on an attribute or a class. |
| [`:read-only`](css/pseudo-read-only.md) | Not planned | all |  | Key the style on an attribute or a class. |
| [`:required`](css/pseudo-required.md) | Not planned | all |  | Key the style on an attribute or a class. |
| [`:default`](css/pseudo-default.md) | Not planned | all |  | Key the style on an attribute or a class. |
| [`:autofill`](css/pseudo-autofill.md) | Not planned | all |  | Key the style on an attribute or a class. |
| [`:valid`](css/pseudo-valid.md) | Not planned | all |  | Key the style on an attribute or a class. |
| [`:invalid`](css/pseudo-invalid.md) | Not planned | all |  | Key the style on an attribute or a class. |
| [`:user-valid`](css/pseudo-user-valid.md) | Not planned | all |  | Key the style on an attribute or a class. |
| [`:user-invalid`](css/pseudo-user-invalid.md) | Not planned | all |  | Key the style on an attribute or a class. |
| [`:link`](css/pseudo-link.md) | Not planned | all |  |  |
| [`:visited`](css/pseudo-visited.md) | Not planned | all |  |  |
| [`:any-link`](css/pseudo-any-link.md) | Not planned | all |  |  |
| [`:target`](css/pseudo-target.md) | Not planned | all |  |  |
| [`:lang()`](css/pseudo-lang.md) | Not planned | all |  |  |
| [`:dir()`](css/pseudo-dir.md) | Not planned | all |  |  |
| [`:modal`](css/pseudo-modal.md) | Not planned | all |  |  |
| [`:popover-open`](css/pseudo-popover-open.md) | Not planned | all |  |  |
| [`:open`](css/pseudo-open.md) | Not planned | all |  |  |
| [`:defined`](css/pseudo-defined.md) | Not planned | all |  |  |
| [`::placeholder`](css/pseudo-placeholder.md) | Supported | all | 0.2.0 |  |
| [`::selection`](css/pseudo-selection.md) | Supported | all | 0.2.0 |  |
| [`::mark()`](css/pseudo-mark.md) | Supported | all | 0.8.0 |  |
| [`::line()`](css/pseudo-line.md) | Supported | all | 0.8.0 |  |
| [`::decoration()`](css/pseudo-decoration.md) | Supported | all | 0.8.0 | `border-radius` takes lengths; a percentage is ignored. |
| [`::gutter`](css/pseudo-gutter.md) | Supported | all | 0.8.0 |  |
| [`::line-number`](css/pseudo-line-number.md) | Supported | all | 0.8.0 |  |
| [`::file-selector-button`](css/pseudo-file-selector-button.md) | Supported | all | 0.2.0 |  |
| [`::-webkit-slider-thumb`](css/pseudo-webkit-slider-thumb.md) | Supported | all | 0.2.0 |  |
| [`::-webkit-slider-runnable-track`](css/pseudo-webkit-slider-runnable-track.md) | Supported | all | 0.2.0 |  |
| [`::-moz-range-thumb`](css/pseudo-moz-range-thumb.md) | Supported | all | 0.2.0 |  |
| [`::-moz-range-track`](css/pseudo-moz-range-track.md) | Supported | all | 0.2.0 |  |
| [`::-webkit-color-swatch`](css/pseudo-webkit-color-swatch.md) | Supported | all | 0.2.0 |  |
| [`::-moz-range-progress`](css/pseudo-moz-range-progress.md) | Not planned | all |  | Matches nothing, without an advisory. Color the filled part with `accent-color`. |
| [`::first-line`](css/pseudo-first-line.md) | Not planned | all |  |  |
| [`::first-letter`](css/pseudo-first-letter.md) | Not planned | all |  |  |
| [`::backdrop`](css/pseudo-backdrop.md) | Not planned | all |  |  |
| [`::highlight()`](css/pseudo-highlight.md) | Not planned | all |  |  |
| [`:host`](css/pseudo-host.md) | Not planned | all |  | There is no shadow DOM, so it matches nothing. |
| [`::part()`](css/pseudo-part.md) | Not planned | all |  | There is no shadow DOM, so it matches nothing. |
| [`::slotted()`](css/pseudo-slotted.md) | Not planned | all |  | There is no shadow DOM, so it matches nothing. |
| [`Namespaced selectors`](css/selector-namespace.md) | Partial | all | 0.2.0 |  |

## At-rules

| Name | Status | Platforms | Since | Notes |
| --- | --- | --- | --- | --- |
| [`@media`](css/at-media.md) | Supported | all | 0.2.0 | A query that uses an unsupported feature drops its whole `@media` block, with an advisory. |
| [`@supports`](css/at-supports.md) | Supported | all | 0.2.0 |  |
| [`@container`](css/at-container.md) | Supported | all | 0.4.0 | A query that uses an unsupported feature (scroll-state queries, style queries on standard properties, `%`, viewport units or `calc()` lengths) drops its whole block, with an advisory. A query container in a pop-out window settles a frame late after that window's own layout moves it. Rules are not ordered by `@layer`, which is not supported. |
| [`@layer`](css/at-layer.md) | Planned | all |  | The rules inside are dropped for now. |
| [`@haptic-pattern`](css/at-haptic-pattern.md) | Supported | Windows, macOS | 0.6.0 |  |
| [`@keyframes`](css/at-keyframes.md) | Supported | all | 0.2.0 |  |
| [`@font-face`](css/at-font-face.md) | Supported | all | 0.2.0 |  |
| [`@import`](css/at-import.md) | Partial | all | 0.2.0 | Remote URLs are not imported. |
| [`@property`](css/at-property.md) | Partial | all | 0.2.0 | Other syntaxes are ignored and the property stays unregistered. Transitions and `element.animate()` do not interpolate a registered property; it snaps to its end value. |
| [`@function`](css/at-function.md) | Supported | all | 0.4.0 | Arguments and results are substituted as written once their type is checked, not as computed values: an `em` in an argument resolves where the result is used. A definition inside a top-level `@container` block applies regardless of the container. Definitions are not ordered by `@layer`, which is not supported. |
| [`@scope`](css/at-scope.md) | Not planned | all |  | Use `<style scoped>`. |
| [`@starting-style`](css/at-starting-style.md) | Partial | all | 0.7.0 | Cascade layers and nested relative selectors follow the engine’s existing CSS nesting limitations. |
| [`@page`](css/at-page.md) | Not planned | all |  |  |
| [`@namespace`](css/at-namespace.md) | Not planned | all |  |  |
| [`@counter-style`](css/at-counter-style.md) | Not planned | all |  | Use `::before { content: "…" }`. |
| [`@font-feature-values`](css/at-font-feature-values.md) | Not planned | all |  |  |

## Media features

A query that uses an unsupported feature drops its whole `@media` block, with an advisory.

| Name | Status | Platforms | Since | Notes |
| --- | --- | --- | --- | --- |
| [`Media types`](css/media-types.md) | Supported | all | 0.2.0 |  |
| [`@media (width)`](css/media-width.md) | Partial | all | 0.2.0 | Only absolute lengths (`px`, `in`, `cm`, `mm`, `Q`, `pt`, `pc`) work; an `em` length drops the whole `@media` block. |
| [`@media (height)`](css/media-height.md) | Partial | all | 0.2.0 | Only absolute lengths (`px`, `in`, `cm`, `mm`, `Q`, `pt`, `pc`) work; an `em` length drops the whole `@media` block. |
| [`Range syntax`](css/media-range-syntax.md) | Partial | all | 0.2.0 | Only absolute lengths (`px`, `in`, `cm`, `mm`, `Q`, `pt`, `pc`) work; an `em` length drops the whole `@media` block. |
| [`@media (currently-power-scheme)`](css/media-currently-power-scheme.md) | Supported | all | 0.7.0 |  |
| [`@media (currently-compute-pressure)`](css/media-currently-compute-pressure.md) | Supported | all | 0.7.0 |  |
| [`@media (prefers-color-scheme)`](css/media-prefers-color-scheme.md) | Supported | all | 0.2.0 |  |
| [`@media (prefers-reduced-motion)`](css/media-prefers-reduced-motion.md) | Supported | all | 0.2.0 |  |
| [`@media (resolution)`](css/media-resolution.md) | Supported | all | 0.2.0 |  |
| [`@media (display-mode)`](css/media-display-mode.md) | Supported | all | 0.2.0 |  |
| [`@media (pointer)`](css/media-pointer.md) | Supported | all | 0.2.0 |  |
| [`@media (hover)`](css/media-hover.md) | Supported | all | 0.2.0 |  |
| [`@media (any-pointer)`](css/media-any-pointer.md) | Partial | Windows, macOS, Linux | 0.2.0 | `coarse` never matches on macOS, whose touch input the host does not deliver. |
| [`@media (any-hover)`](css/media-any-hover.md) | Supported | all | 0.2.0 |  |
| [`Logical operators in media queries`](css/media-logical-operators.md) | Supported | all | 0.2.0 |  |
| [`@media (orientation)`](css/media-orientation.md) | Not planned | all |  | Use viewport width and height breakpoints, or test a size container with `@container (orientation: landscape)`. |
| [`@media (aspect-ratio)`](css/media-aspect-ratio.md) | Not planned | all |  | For an exact window ratio, compare `innerWidth` and `innerHeight` on resize. |
| [`@media (prefers-contrast)`](css/media-prefers-contrast.md) | Not planned | all |  |  |
| [`@media (prefers-reduced-transparency)`](css/media-prefers-reduced-transparency.md) | Partial | Windows, macOS, Linux | 0.4.0 | macOS and Linux always answer `no-preference`. |
| [`@media (forced-colors)`](css/media-forced-colors.md) | Not planned | all |  |  |
| [`@media (inverted-colors)`](css/media-inverted-colors.md) | Not planned | all |  |  |
| [`@media (color)`](css/media-color.md) | Not planned | all |  |  |
| [`@media (color-gamut)`](css/media-color-gamut.md) | Not planned | all |  |  |
| [`@media (dynamic-range)`](css/media-dynamic-range.md) | Partial | Windows, macOS, Linux | 0.4.0 | Linux always answers `standard`. |
| [`@media (video-dynamic-range)`](css/media-video-dynamic-range.md) | Partial | Windows, macOS, Linux | 0.4.0 | Linux always answers `standard`. |
| [`@media (scripting)`](css/media-scripting.md) | Not planned | all |  |  |
| [`@media (update)`](css/media-update.md) | Not planned | all |  |  |
| [`@media (-webkit-device-pixel-ratio)`](css/media-webkit-device-pixel-ratio.md) | Not planned | all |  | Use `resolution` and `width`. |
| [`@media (device-width)`](css/media-device-width.md) | Supported | all | 0.4.0 | Only absolute lengths (`px`, `in`, `cm`, `mm`, `Q`, `pt`, `pc`) work; an `em` length drops the whole `@media` block. |
| [`@media (device-height)`](css/media-device-height.md) | Supported | all | 0.4.0 | Only absolute lengths (`px`, `in`, `cm`, `mm`, `Q`, `pt`, `pc`) work; an `em` length drops the whole `@media` block. |
| [`Custom media queries`](css/media-custom-media.md) | Not planned | all |  |  |

## Values and units

| Name | Status | Platforms | Since | Notes |
| --- | --- | --- | --- | --- |
| [`px`](css/unit-px.md) | Supported | all | 0.2.0 |  |
| [`%`](css/unit-percent.md) | Supported | all | 0.2.0 |  |
| [`em`](css/unit-em.md) | Supported | all | 0.2.0 |  |
| [`rem`](css/unit-rem.md) | Supported | all | 0.2.0 |  |
| [`ch`](css/unit-ch.md) | Supported | all | 0.2.0 |  |
| [`ex`](css/unit-ex.md) | Supported | all | 0.2.0 |  |
| [`rch`](css/unit-rch.md) | Partial | all | 0.2.0 | Not measured from the root element's font: `1rch` is always half of `1rem`. |
| [`rex`](css/unit-rex.md) | Partial | all | 0.2.0 | Not measured from the root element's font: `1rex` is always half of `1rem`. |
| [`vw`](css/unit-vw.md) | Supported | all | 0.2.0 |  |
| [`vh`](css/unit-vh.md) | Supported | all | 0.2.0 |  |
| [`vmin`](css/unit-vmin.md) | Supported | all | 0.2.0 |  |
| [`vmax`](css/unit-vmax.md) | Supported | all | 0.2.0 |  |
| [`vi`](css/unit-vi.md) | Supported | all | 0.2.0 |  |
| [`vb`](css/unit-vb.md) | Supported | all | 0.2.0 |  |
| [`in`](css/unit-in.md) | Partial | all | 0.2.0 | A bare physical length in a declaration such as `width: 1in` leaves the previous width in effect. Use CSS pixels for a size declaration. One CSS inch equals 96 CSS pixels. |
| [`cm`](css/unit-cm.md) | Partial | all | 0.2.0 | A bare physical length in a declaration such as `width: 1in` leaves the previous width in effect. Use CSS pixels for a size declaration. One CSS inch equals 96 CSS pixels. |
| [`mm`](css/unit-mm.md) | Partial | all | 0.2.0 | A bare physical length in a declaration such as `width: 1in` leaves the previous width in effect. Use CSS pixels for a size declaration. One CSS inch equals 96 CSS pixels. |
| [`pt`](css/unit-pt.md) | Partial | all | 0.2.0 | A bare physical length in a declaration such as `width: 1in` leaves the previous width in effect. Use CSS pixels for a size declaration. One CSS inch equals 96 CSS pixels. |
| [`pc`](css/unit-pc.md) | Partial | all | 0.2.0 | A bare physical length in a declaration such as `width: 1in` leaves the previous width in effect. Use CSS pixels for a size declaration. One CSS inch equals 96 CSS pixels. |
| [`Q`](css/unit-q.md) | Partial | all | 0.2.0 | A bare physical length in a declaration such as `width: 1in` leaves the previous width in effect. Use CSS pixels for a size declaration. One CSS inch equals 96 CSS pixels. |
| [`lh`](css/unit-lh.md) | Not planned | all |  | Ignored without an advisory. |
| [`rlh`](css/unit-rlh.md) | Not planned | all |  | Ignored without an advisory. |
| [`Container query units`](css/unit-container.md) | Supported | all | 0.4.0 | Inside `@keyframes` they resolve against the window. |
| [`calc()`](css/function-calc.md) | Partial | all | 0.2.0 | Mixing `%` and a length works in sizes, `flex-basis`, insets, margins, padding, gaps and `border-radius`. In `translate()`, `translateX()` and `translateY()`, a `calc()` that mixes `%` or font-relative units with `px`, such as `calc(-100% - 8px)`, is skipped with an advisory while the other transform functions apply. Chain functions instead: `translateX(-100%) translateX(-8px)`. |
| [`min()`](css/function-min.md) | Partial | all | 0.2.0 |  |
| [`max()`](css/function-max.md) | Partial | all | 0.2.0 |  |
| [`clamp()`](css/function-clamp.md) | Partial | all | 0.2.0 |  |
| [`round()`](css/function-round.md) | Supported | all | 0.2.0 |  |
| [`mod()`](css/function-mod.md) | Supported | all | 0.2.0 |  |
| [`abs()`](css/function-abs.md) | Supported | all | 0.2.0 |  |
| [`sign()`](css/function-sign.md) | Supported | all | 0.2.0 |  |
| [`pow()`](css/function-pow.md) | Supported | all | 0.2.0 |  |
| [`sqrt()`](css/function-sqrt.md) | Supported | all | 0.2.0 |  |
| [`hypot()`](css/function-hypot.md) | Supported | all | 0.2.0 |  |
| [`exp()`](css/function-exp.md) | Supported | all | 0.2.0 |  |
| [`log()`](css/function-log.md) | Supported | all | 0.2.0 |  |
| [`sin()`](css/function-sin.md) | Supported | all | 0.2.0 |  |
| [`cos()`](css/function-cos.md) | Supported | all | 0.2.0 |  |
| [`tan()`](css/function-tan.md) | Supported | all | 0.2.0 |  |
| [`asin()`](css/function-asin.md) | Supported | all | 0.2.0 |  |
| [`acos()`](css/function-acos.md) | Supported | all | 0.2.0 |  |
| [`atan()`](css/function-atan.md) | Supported | all | 0.2.0 |  |
| [`atan2()`](css/function-atan2.md) | Supported | all | 0.2.0 |  |
| [`sibling-index()`](css/function-sibling-index.md) | Partial | all | 0.7.0 | Numeric values use the mapper’s supported CSS math and property grammars. |
| [`sibling-count()`](css/function-sibling-count.md) | Partial | all | 0.7.0 | Numeric values use the mapper’s supported CSS math and property grammars. |
| [`var()`](css/function-var.md) | Supported | all | 0.2.0 |  |
| [`Custom properties (`--*`)`](css/custom-properties.md) | Supported | all | 0.2.0 |  |
| [`<dashed-function>`](css/dashed-function.md) | Supported | all | 0.4.0 |  |
| [`env()`](css/function-env.md) | Supported | all | 0.2.0 |  |
| [`attr()`](css/function-attr.md) | Not planned | all |  |  |
| [`inherit`](css/keyword-inherit.md) | Partial | all | 0.2.0 | It does not undo a value that an earlier rule sets on the same element, and on other properties that do not inherit, such as `background-color`, it changes nothing. Neither case prints an advisory. |
| [`initial`](css/keyword-initial.md) | Partial | all | 0.2.0 | On other properties it is not applied, with an advisory. Write the initial value itself, such as `none` or `auto`. |
| [`unset`](css/keyword-unset.md) | Partial | all | 0.2.0 | On other properties it is not applied, with an advisory. Write the initial value itself, such as `none` or `auto`. |
| [`revert`](css/keyword-revert.md) | Partial | all | 0.2.0 | On other properties it is not applied, with an advisory. |
| [`all`](css/all.md) | Not planned | all |  |  |
| [`calc-size()`](css/function-calc-size.md) | Supported | all | 0.4.0 | The calculation is linear in `size`: `min()`, `max()`, `clamp()` and the stepped functions around `size`, and a percentage multiplied by `size`, make the declaration invalid. A box is measured with every other `calc-size()` box in the same layout at its basis, so a `calc-size()` box inside another sees its parent's basis size. `stretch` is not a basis. |
| [`anchor-size()`](css/function-anchor-size.md) | Not planned | all |  |  |

## Vendor prefixes

Write unprefixed properties. Skathi reads a set of `-webkit-` spellings as the unprefixed property, which then has that property's status. Every other vendor-prefixed property is dropped without an advisory, as Chromium drops what it does not know.

| Name | Status | Platforms | Since | Notes |
| --- | --- | --- | --- | --- |
| [`Vendor-prefixed properties`](css/feature-vendor-prefixes.md) | Partial | all | 0.2.0 | Every other vendor-prefixed property (`-moz-`, `-ms-`, `-o-`, and the remaining `-webkit-` ones such as `-webkit-touch-callout` or `-webkit-tap-highlight-color`) is dropped without an advisory, as Chromium drops what it does not know. `-webkit-mask-*` is the exception: it is dropped with an advisory to use the unprefixed `mask-*`. The legacy flexbox does not lay out: `display: -webkit-box` lays out as `block`, `-webkit-box-orient`, `-webkit-box-align` and `-webkit-box-pack` are accepted and change nothing, and the other `-webkit-box-*` properties are not applied. Use `display: flex`. Write unprefixed properties. |

## Additional properties

| Name | Status | Platforms | Since | Notes |
| --- | --- | --- | --- | --- |
| [`animation-range-end`](css/animation-range-end.md) | Unsupported | all |  |  |
| [`animation-range-start`](css/animation-range-start.md) | Unsupported | all |  |  |
| [`border-block-color`](css/border-block-color.md) | Unsupported | all |  |  |
| [`border-block-end`](css/border-block-end.md) | Unsupported | all |  |  |
| [`border-block-end-color`](css/border-block-end-color.md) | Unsupported | all |  |  |
| [`border-block-end-style`](css/border-block-end-style.md) | Unsupported | all |  |  |
| [`border-block-end-width`](css/border-block-end-width.md) | Unsupported | all |  |  |
| [`border-block-start`](css/border-block-start.md) | Unsupported | all |  |  |
| [`border-block-start-color`](css/border-block-start-color.md) | Unsupported | all |  |  |
| [`border-block-start-style`](css/border-block-start-style.md) | Unsupported | all |  |  |
| [`border-block-start-width`](css/border-block-start-width.md) | Unsupported | all |  |  |
| [`border-block-style`](css/border-block-style.md) | Unsupported | all |  |  |
| [`border-block-width`](css/border-block-width.md) | Unsupported | all |  |  |
| [`border-bottom`](css/border-bottom.md) | Supported | all |  |  |
| [`border-bottom-color`](css/border-bottom-color.md) | Supported | all |  |  |
| [`border-bottom-left-radius`](css/border-bottom-left-radius.md) | Supported | all |  |  |
| [`border-bottom-right-radius`](css/border-bottom-right-radius.md) | Supported | all |  |  |
| [`border-bottom-style`](css/border-bottom-style.md) | Supported | all |  |  |
| [`border-bottom-width`](css/border-bottom-width.md) | Supported | all |  |  |
| [`border-end-end-radius`](css/border-end-end-radius.md) | Unsupported | all |  |  |
| [`border-end-start-radius`](css/border-end-start-radius.md) | Unsupported | all |  |  |
| [`border-image-outset`](css/border-image-outset.md) | Unsupported | all |  |  |
| [`border-image-repeat`](css/border-image-repeat.md) | Unsupported | all |  |  |
| [`border-image-slice`](css/border-image-slice.md) | Unsupported | all |  |  |
| [`border-image-source`](css/border-image-source.md) | Unsupported | all |  |  |
| [`border-image-width`](css/border-image-width.md) | Unsupported | all |  |  |
| [`border-inline-color`](css/border-inline-color.md) | Unsupported | all |  |  |
| [`border-inline-end`](css/border-inline-end.md) | Unsupported | all |  |  |
| [`border-inline-end-color`](css/border-inline-end-color.md) | Unsupported | all |  |  |
| [`border-inline-end-style`](css/border-inline-end-style.md) | Unsupported | all |  |  |
| [`border-inline-end-width`](css/border-inline-end-width.md) | Unsupported | all |  |  |
| [`border-inline-start`](css/border-inline-start.md) | Unsupported | all |  |  |
| [`border-inline-start-color`](css/border-inline-start-color.md) | Unsupported | all |  |  |
| [`border-inline-start-style`](css/border-inline-start-style.md) | Unsupported | all |  |  |
| [`border-inline-start-width`](css/border-inline-start-width.md) | Unsupported | all |  |  |
| [`border-inline-style`](css/border-inline-style.md) | Unsupported | all |  |  |
| [`border-inline-width`](css/border-inline-width.md) | Unsupported | all |  |  |
| [`border-left`](css/border-left.md) | Supported | all |  |  |
| [`border-left-color`](css/border-left-color.md) | Supported | all |  |  |
| [`border-left-style`](css/border-left-style.md) | Supported | all |  |  |
| [`border-left-width`](css/border-left-width.md) | Supported | all |  |  |
| [`border-right`](css/border-right.md) | Supported | all |  |  |
| [`border-right-color`](css/border-right-color.md) | Supported | all |  |  |
| [`border-right-style`](css/border-right-style.md) | Supported | all |  |  |
| [`border-right-width`](css/border-right-width.md) | Supported | all |  |  |
| [`border-start-end-radius`](css/border-start-end-radius.md) | Unsupported | all |  |  |
| [`border-top`](css/border-top.md) | Supported | all |  |  |
| [`border-top-color`](css/border-top-color.md) | Supported | all |  |  |
| [`border-top-left-radius`](css/border-top-left-radius.md) | Supported | all |  |  |
| [`border-top-right-radius`](css/border-top-right-radius.md) | Supported | all |  |  |
| [`border-top-style`](css/border-top-style.md) | Supported | all |  |  |
| [`border-top-width`](css/border-top-width.md) | Supported | all |  |  |
| [`box-align`](css/box-align.md) | Unsupported | all |  |  |
| [`box-direction`](css/box-direction.md) | Unsupported | all |  |  |
| [`box-flex`](css/box-flex.md) | Unsupported | all |  |  |
| [`box-flex-group`](css/box-flex-group.md) | Unsupported | all |  |  |
| [`box-lines`](css/box-lines.md) | Unsupported | all |  |  |
| [`box-ordinal-group`](css/box-ordinal-group.md) | Unsupported | all |  |  |
| [`box-orient`](css/box-orient.md) | Unsupported | all |  |  |
| [`box-pack`](css/box-pack.md) | Unsupported | all |  |  |
| [`caption-side`](css/caption-side.md) | Unsupported | all |  |  |
| [`caret`](css/caret.md) | Unsupported | all |  |  |
| [`color-interpolation`](css/color-interpolation.md) | Unsupported | all |  |  |
| [`color-interpolation-filters`](css/color-interpolation-filters.md) | Unsupported | all |  |  |
| [`color-rendering`](css/color-rendering.md) | Unsupported | all |  |  |
| [`column-span`](css/column-span.md) | Unsupported | all |  |  |
| [`corner`](css/corner.md) | Unsupported | all |  |  |
| [`corner-block-end-shape`](css/corner-block-end-shape.md) | Supported | all |  |  |
| [`corner-block-start-shape`](css/corner-block-start-shape.md) | Supported | all |  |  |
| [`corner-bottom-left`](css/corner-bottom-left.md) | Unsupported | all |  |  |
| [`corner-bottom-left-shape`](css/corner-bottom-left-shape.md) | Supported | all |  |  |
| [`corner-bottom-right`](css/corner-bottom-right.md) | Unsupported | all |  |  |
| [`corner-bottom-right-shape`](css/corner-bottom-right-shape.md) | Supported | all |  |  |
| [`corner-bottom-shape`](css/corner-bottom-shape.md) | Supported | all |  |  |
| [`corner-end-end-shape`](css/corner-end-end-shape.md) | Supported | all |  |  |
| [`corner-end-start-shape`](css/corner-end-start-shape.md) | Supported | all |  |  |
| [`corner-inline-end-shape`](css/corner-inline-end-shape.md) | Supported | all |  |  |
| [`corner-inline-start-shape`](css/corner-inline-start-shape.md) | Supported | all |  |  |
| [`corner-left-shape`](css/corner-left-shape.md) | Supported | all |  |  |
| [`corner-right-shape`](css/corner-right-shape.md) | Supported | all |  |  |
| [`corner-start-end-shape`](css/corner-start-end-shape.md) | Supported | all |  |  |
| [`corner-start-start-shape`](css/corner-start-start-shape.md) | Supported | all |  |  |
| [`corner-top-left`](css/corner-top-left.md) | Unsupported | all |  |  |
| [`corner-top-left-shape`](css/corner-top-left-shape.md) | Supported | all |  |  |
| [`corner-top-right`](css/corner-top-right.md) | Unsupported | all |  |  |
| [`corner-top-right-shape`](css/corner-top-right-shape.md) | Supported | all |  |  |
| [`corner-top-shape`](css/corner-top-shape.md) | Supported | all |  |  |
| [`empty-cells`](css/empty-cells.md) | Unsupported | all |  |  |
| [`flex-align`](css/flex-align.md) | Unsupported | all |  |  |
| [`flex-item-align`](css/flex-item-align.md) | Unsupported | all |  |  |
| [`flex-line-pack`](css/flex-line-pack.md) | Unsupported | all |  |  |
| [`flex-negative`](css/flex-negative.md) | Unsupported | all |  |  |
| [`flex-order`](css/flex-order.md) | Unsupported | all |  |  |
| [`flex-pack`](css/flex-pack.md) | Unsupported | all |  |  |
| [`flex-positive`](css/flex-positive.md) | Unsupported | all |  |  |
| [`flex-preferred-size`](css/flex-preferred-size.md) | Unsupported | all |  |  |
| [`font-palette`](css/font-palette.md) | Unsupported | all |  |  |
| [`grid-column-end`](css/grid-column-end.md) | Partial | all |  |  |
| [`grid-column-start`](css/grid-column-start.md) | Partial | all |  |  |
| [`grid-row-end`](css/grid-row-end.md) | Partial | all |  |  |
| [`grid-row-start`](css/grid-row-start.md) | Partial | all |  |  |
| [`inset-block-end`](css/inset-block-end.md) | Supported | all |  |  |
| [`inset-block-start`](css/inset-block-start.md) | Supported | all |  |  |
| [`inset-inline-end`](css/inset-inline-end.md) | Supported | all |  |  |
| [`inset-inline-start`](css/inset-inline-start.md) | Supported | all |  |  |
| [`margin-block-end`](css/margin-block-end.md) | Supported | all |  |  |
| [`margin-block-start`](css/margin-block-start.md) | Supported | all |  |  |
| [`margin-bottom`](css/margin-bottom.md) | Supported | all |  |  |
| [`margin-inline-end`](css/margin-inline-end.md) | Supported | all |  |  |
| [`margin-inline-start`](css/margin-inline-start.md) | Supported | all |  |  |
| [`margin-left`](css/margin-left.md) | Supported | all |  |  |
| [`margin-right`](css/margin-right.md) | Supported | all |  |  |
| [`margin-top`](css/margin-top.md) | Supported | all |  |  |
| [`marker-end`](css/marker-end.md) | Unsupported | all |  |  |
| [`marker-mid`](css/marker-mid.md) | Unsupported | all |  |  |
| [`marker-side`](css/marker-side.md) | Unsupported | all |  |  |
| [`marker-start`](css/marker-start.md) | Unsupported | all |  |  |
| [`mask-border-mode`](css/mask-border-mode.md) | Unsupported | all |  |  |
| [`mask-border-outset`](css/mask-border-outset.md) | Unsupported | all |  |  |
| [`mask-border-repeat`](css/mask-border-repeat.md) | Unsupported | all |  |  |
| [`mask-border-slice`](css/mask-border-slice.md) | Unsupported | all |  |  |
| [`mask-border-source`](css/mask-border-source.md) | Unsupported | all |  |  |
| [`mask-border-width`](css/mask-border-width.md) | Unsupported | all |  |  |
| [`mask-box-image`](css/mask-box-image.md) | Unsupported | all |  |  |
| [`mask-box-image-outset`](css/mask-box-image-outset.md) | Unsupported | all |  |  |
| [`mask-box-image-repeat`](css/mask-box-image-repeat.md) | Unsupported | all |  |  |
| [`mask-box-image-slice`](css/mask-box-image-slice.md) | Unsupported | all |  |  |
| [`mask-box-image-source`](css/mask-box-image-source.md) | Unsupported | all |  |  |
| [`mask-box-image-width`](css/mask-box-image-width.md) | Unsupported | all |  |  |
| [`mask-position-x`](css/mask-position-x.md) | Supported | all |  |  |
| [`mask-position-y`](css/mask-position-y.md) | Supported | all |  |  |
| [`mask-source-type`](css/mask-source-type.md) | Unsupported | all |  |  |
| [`-moz-osx-font-smoothing`](css/moz-osx-font-smoothing.md) | Unsupported | all |  |  |
| [`overscroll-behavior-block`](css/overscroll-behavior-block.md) | Supported | all |  |  |
| [`overscroll-behavior-inline`](css/overscroll-behavior-inline.md) | Supported | all |  |  |
| [`overscroll-behavior-x`](css/overscroll-behavior-x.md) | Supported | all |  |  |
| [`overscroll-behavior-y`](css/overscroll-behavior-y.md) | Supported | all |  |  |
| [`padding-block-end`](css/padding-block-end.md) | Supported | all |  |  |
| [`padding-block-start`](css/padding-block-start.md) | Supported | all |  |  |
| [`padding-bottom`](css/padding-bottom.md) | Supported | all |  |  |
| [`padding-inline-end`](css/padding-inline-end.md) | Supported | all |  |  |
| [`padding-inline-start`](css/padding-inline-start.md) | Supported | all |  |  |
| [`padding-left`](css/padding-left.md) | Supported | all |  |  |
| [`padding-right`](css/padding-right.md) | Supported | all |  |  |
| [`padding-top`](css/padding-top.md) | Supported | all |  |  |
| [`scroll-margin-block`](css/scroll-margin-block.md) | Supported | all |  |  |
| [`scroll-margin-block-end`](css/scroll-margin-block-end.md) | Supported | all |  |  |
| [`scroll-margin-block-start`](css/scroll-margin-block-start.md) | Supported | all |  |  |
| [`scroll-margin-bottom`](css/scroll-margin-bottom.md) | Supported | all |  |  |
| [`scroll-margin-inline`](css/scroll-margin-inline.md) | Supported | all |  |  |
| [`scroll-margin-inline-end`](css/scroll-margin-inline-end.md) | Supported | all |  |  |
| [`scroll-margin-inline-start`](css/scroll-margin-inline-start.md) | Supported | all |  |  |
| [`scroll-margin-left`](css/scroll-margin-left.md) | Supported | all |  |  |
| [`scroll-margin-right`](css/scroll-margin-right.md) | Supported | all |  |  |
| [`scroll-margin-top`](css/scroll-margin-top.md) | Supported | all |  |  |
| [`scroll-padding-block`](css/scroll-padding-block.md) | Supported | all |  |  |
| [`scroll-padding-block-end`](css/scroll-padding-block-end.md) | Supported | all |  |  |
| [`scroll-padding-block-start`](css/scroll-padding-block-start.md) | Supported | all |  |  |
| [`scroll-padding-bottom`](css/scroll-padding-bottom.md) | Supported | all |  |  |
| [`scroll-padding-inline`](css/scroll-padding-inline.md) | Supported | all |  |  |
| [`scroll-padding-inline-end`](css/scroll-padding-inline-end.md) | Supported | all |  |  |
| [`scroll-padding-inline-start`](css/scroll-padding-inline-start.md) | Supported | all |  |  |
| [`scroll-padding-left`](css/scroll-padding-left.md) | Supported | all |  |  |
| [`scroll-padding-right`](css/scroll-padding-right.md) | Supported | all |  |  |
| [`scroll-padding-top`](css/scroll-padding-top.md) | Supported | all |  |  |
| [`text-emphasis-color`](css/text-emphasis-color.md) | Unsupported | all |  |  |
| [`text-emphasis-position`](css/text-emphasis-position.md) | Unsupported | all |  |  |
| [`text-emphasis-style`](css/text-emphasis-style.md) | Unsupported | all |  |  |
| [`text-size-adjust`](css/text-size-adjust.md) | Unsupported | all |  |  |
| [`view-transition-group`](css/view-transition-group.md) | Unsupported | all |  |  |
| [`-webkit-app-region`](css/webkit-app-region.md) | Supported | all |  |  |
| [`-webkit-line-clamp`](css/webkit-line-clamp.md) | Partial | all |  |  |
| [`-webkit-mask-composite`](css/webkit-mask-composite.md) | Supported | all |  |  |
| [`-webkit-tap-highlight-color`](css/webkit-tap-highlight-color.md) | Unsupported | all |  |  |
| [`-webkit-text-stroke-color`](css/webkit-text-stroke-color.md) | Unsupported | all |  |  |
| [`-webkit-text-stroke-width`](css/webkit-text-stroke-width.md) | Unsupported | all |  |  |
| [`-webkit-touch-callout`](css/webkit-touch-callout.md) | Unsupported | all |  |  |
| [`window-drag`](css/window-drag.md) | Supported | all |  |  |
| [`word-wrap`](css/word-wrap.md) | Supported | all |  |  |
| [`zoom`](css/zoom.md) | Unsupported | all |  |  |
