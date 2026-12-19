# Effects

> Inspect an effect, try a different --shading value on a live element and inspect GPU shader bindings.

Source: https://skathi.land/devtools/effects/


The Showcase app uses a lens effect on its Shaders page. To see how much the dispersion changes the glass, try a different `--shading` value while the app runs.

## Tune an effect

1. Pick the element in [Elements](elements.md). Open **Application** (Ctrl+6), choose **Effects** and click **Inspect node** beside the selected node’s id. You can also select a row under **Shaded nodes**.
2. Under **Properties**, compare **Authored**, the value from the app, with **Value**, the value in use. **Declarations** shows the CSS rules that set the effect.
3. Choose **Set shading** and enter just the value, for example `lens(22px, 32px, 0.45, #ffffff0d)`. Press Enter to try it in the app.
4. Use **Reset** to drop the override. To keep the result, put `--shading: lens(22px, 32px, 0.45, #ffffff0d);` in your stylesheet.

*The selected lens has an override of 0.45 for dispersion. The authored declaration still shows 0.2.*

Edits affect only the running app. You can inspect the loaded effects and their manifests in the same section.

## GPU shaders

For a pass run through `window.gpu`, open **GPU shaders** in **Application** and refresh after the pass runs. Inspect its bindings and try new values for fields written through a uniform writer. Use the sliders or enter a number or vector, then choose **Reset** to return to the default. Directly supplied buffers are read-only here.

## See also

- [Writing and applying shader effects](../css/shading.md)
