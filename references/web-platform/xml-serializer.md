# XMLSerializer

> Serializes a DOM tree to an XML string.

Source: https://skathi.land/web-platform/xml-serializer/

- Kind: Interface (DOM and events)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- MDN: https://developer.mozilla.org/docs/Web/API/XMLSerializer
- [Rust source](https://github.com/argon-chat/redjs/blob/master/redjs/src/webapi/xmlser.rs)

## Instance members

| Kind | Members |
| --- | --- |
| Methods | `serializeToString` |

## Examples

### Export an inline SVG chart as a file

Call it from a click handler: the save picker needs a user gesture.

```ts
export async function exportChart(svg: SVGSVGElement) {
  const markup = new XMLSerializer().serializeToString(svg);
  const handle = await showSaveFilePicker({
    suggestedName: "chart.svg",
    types: [{ description: "SVG image", accept: { "image/svg+xml": [".svg"] } }],
  });
  const writable = await handle.createWritable();
  await writable.write(markup);
  await writable.close();
}
```

## Edge cases

- An element in a namespace declares it once on the outermost element that needs it; children reuse the declaration.
- Text escapes `&`, `<` and `>`; attribute values also escape quotes and newlines.
- An argument that is not a node throws a `TypeError`.

## Related

- [DOMParser](dom-parser.md)
