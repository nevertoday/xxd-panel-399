---
name: xxd-panel-399
description: "XXD Panel 399｜Wobbly Ink Picture Book: keeps the photograph in the upper half and redraws its main subject, gestures and telling objects below as a European picture-book illustration on warm white. The drawing uses trembling free black ink, open broken contours, dry-brush ink masses and coloured-pencil hatching, with naive, slightly skewed shapes. Black, white and grey carry most of the image; one vivid colour drawn from the photograph marks a few key strokes. The subject sits centrally in a stable triangular arrangement, with small objects balancing it at the sides, broad margins and more open space above than below. No lettering or decoration is added to the drawing. Outputs PNG top-bottom comparisons, design-only images, or phone/tablet/desktop/watch wallpapers, from one photo or a folder. Use when the user invokes xxd-panel-399 or asks for a wobbly ink, picture-book drawing with a single colour accent from a photo."
---

# XXD Panel 399

Create finished PNG artwork from the current user-supplied photograph or image directory. Read `references/original-prompt/zh-CN.md` completely immediately before every generation. That Chinese source brief is the sole creative and aesthetic authority; never summarise, translate, blend, or replace it with this file, a README, a sample, or another Panel.

Read `references/soldier-runtime.md` completely immediately before building every generation request. It is the sole family runtime contract for parameters, preference reuse, directory batches, preflight, prompt assembly, bitmap execution, output isolation, and acceptance. This Skill must not write a second art direction or a second runtime.

## Panel-specific overlay

Keep the photograph in the upper half. In the lower half, redraw its main subject, gestures and telling objects as a European picture-book illustration on a warm white ground. Reduce forms with naive distortion; turn small incidental objects into casual doodle symbols. Use trembling free black ink lines, open broken contours, dry-brush ink masses and coloured-pencil hatching, letting wobbly strokes and skewed perspective carry the handmade quality. Take hues from the photograph. Let black, white and grey carry the drawing, with only its most vivid colour used as a high-chroma accent on a few key strokes. Keep the overall value high, the colours clean and bright, and the contrast between achromatic fields and the single accent clear. Arrange the subject on the central axis in a stable triangle, with small objects on both sides as diagonal counterweights. Gather the drawing in the centre of the lower half, occupying most of that area; leave broad margins on all four sides and more head space than foot space. Add no decoration to empty areas and no lettering anywhere in the illustration. Let the result feel playful, intimate, relaxed, gently humorous and hand drawn, like a picture-book page. Reject realistic rendering in the lower half, closed polished contours, multiple accent colours, crowded detail, added decorative marks, and any text.

These overlay rules add to `references/soldier-runtime.md`. They never replace the source brief or the family runtime contract.

Write every selected final PNG directly inside one fresh task directory under `~/Desktop/xxd/xxd-panel-399/` (or the explicit `--out` root). Use collision-safe filenames; do not create source, mode, or size subdirectories and do not generate an automatic contact sheet.

## References

- `references/soldier-runtime.md` — family runtime contract used at generation time
- `references/original-prompt/zh-CN.md` — canonical source brief used at runtime
- `references/original-prompt/README.md` — translation index and authority note
- `references/runtime-preferences.md` — safe delivery-preference reuse
- `references/sample-workflow.md` — sample-artwork maintenance only; never a runtime prerequisite
- `references/xxd-panel-399-prompt.zh-CN.md` and `.en.md` — delivery adapter notes matching the family runtime blocks
