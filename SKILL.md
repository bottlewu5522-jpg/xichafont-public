---
name: xichafont
description: Generate pure white-background black handwritten typography image assets from user-provided Chinese, English, numbers, or mixed copy. Use when the user asks for xichafont, 喜茶感手写字体, loose naive marker or pencil-like lettering, hand-written stroke-by-stroke font material, or lively uneven new-tea-style typography. The primary output is an image; include the prompt as a secondary reusable note.
---

# Xichafont

## Purpose

Create a white-background typography asset from user copy: black, loose, naive hand-written lettering with slightly thicker-than-fine strokes, subtle dry-pencil texture, visible stroke-by-stroke construction, uneven stroke lengths, awkward childlike structure, and a wobbly east-west layout rhythm. The output should feel like informal new-tea poster handwriting by a person, not a font, while avoiding direct copying of any brand logo, proprietary typeface, or exact reference layout.

Use ImageGen directly when the user asks to generate a result. Do not stop at writing a prompt unless the user explicitly asks for prompt-only output.

## Workflow

1. Read the user's exact copy and preserve its characters, punctuation, casing, and numbers unless they ask for rewriting.
2. Choose a layout:
   - Short phrase: one line or two loose lines with uneven character positions.
   - Medium Chinese sentence: two to four lines, with natural breaks after phrases and visibly varied line lengths.
   - English: lowercase-friendly, naive marker handwriting, spaced but readable.
   - Mixed Chinese, English, and numbers: keep numbers hand-drawn and slightly inconsistent, not typographic.
3. Before generation, plan a non-rendered counter-slant sequence for each line. Use an irregular mix such as left, upright, right, left, right, upright; do not let three neighboring characters share one lean direction.
4. Generate a white-background typography image with ImageGen.
5. Return the image and a short reusable prompt note. Keep the prompt secondary.
6. If the generated text is misspelled, missing characters, too decorative, too neat, too menu-like, or not black-on-white, regenerate with stricter text preservation and stronger rough-handwriting language.

## Required Visual Rules

- Pure white background, no poster texture, no paper grain, no product photo, no logo, no border.
- Black handwriting only; use a fine-to-medium dry marker or dark pencil look, just a little heavier than thin pen writing, with subtle grain, tiny stroke breaks, lightly rough edges, and modest density variation.
- Each stroke should be visibly written one by one: slight gaps between separate strokes, incomplete joins, lifted-pen breaks, small wobbles, and non-parallel edges.
- Stroke lengths must vary: make repeated horizontals, verticals, dots, hooks, and slashes intentionally longer or shorter than a font would make them.
- Prefer simple blunt strokes over elegant curves. Many strokes may be awkwardly straight, overextended, underextended, or placed slightly too high/low.
- Avoid thin hairline writing, smooth vector lines, uniform pen width, or outline-like digital strokes.
- Avoid heavy brush strokes, dense black blocks, ink pooling, thick filled strokes, or characters whose strokes merge together.
- Avoid excessive sandy texture, powdery noise, dirty speckles, or grain that overpowers the letterforms.
- Loose, human, imperfect stroke placement: uneven baseline, varied character size, irregular character width, drifting radicals, non-uniform spacing, and each character having its own tilt center.
- Do not give all characters the same slant. Mix visibly left-leaning, right-leaning, upright, top-heavy, and bottom-heavy characters.
- For every line with five or more characters, include all three orientations: left-leaning, upright, and right-leaning. Keep left and right leans roughly balanced, and never let more than two adjacent characters lean the same way.
- Vary both the whole-character rotation and the dominant structural axis. A character does not count as left-leaning if its main vertical skeleton still tilts right.
- Keep the average direction of each line visually neutral. The line may wobble, but it must not read as one shared rightward or leftward italic angle.
- Make the phrase visibly east-west wobbly: rotate whole characters by different small angles, push some characters higher or lower, and avoid a straight horizontal row.
- Use a broken baseline, not a single baseline: characters may step up, dip down, float, or sag independently while the phrase remains readable.
- Build characters like untrained handwriting: radicals can be too far apart, squeezed together, vertically mismatched, or placed with naive geometry.
- Make adjacent characters feel hand-arranged, not typeset: inconsistent gaps, uneven vertical position, occasional cramped strokes, and occasional over-wide strokes.
- Make the result lively and slightly naive. It may feel young, clumsy, and spontaneous, but must stay readable.
- Preserve generous white space around the lettering so the result can be used as a design material.

## Avoid

- Do not include the HEYTEA logo, brand marks, cups, fruit, tea leaves, store scenes, campaign layouts, or decorative illustrations unless the user explicitly asks for extra elements.
- Do not imitate a protected brand typeface exactly. Describe the style as loose new-tea handwritten poster lettering.
- Do not use brush calligraphy, ink wash, seal script, cute cartoon bubble letters, chalkboard lettering, neon, 3D, gradients, stickers, or colored backgrounds.
- Do not make the text look like a Thai restaurant menu font, a neat handwritten font from a font library, or a polished digital lettering style.
- Do not align every character to the same baseline. Do not use even character boxes, balanced kerning, uniform stroke thickness, or perfectly smooth strokes.
- Do not place characters like stickers along a straight row. If the style looks right but the phrase is horizontally straight, regenerate with stronger character rotation and vertical offsets.
- Do not solve wobble with one shared diagonal. Avoid rows where nearly every main vertical stroke tilts right or nearly every character tilts left; upright characters alone are not enough to counter a one-way drift.
- Do not make repeated strokes the same length. Avoid tidy proportional skeletons that reveal a font engine.
- Do not make strokes too thin or too thick. If the lettering looks delicate, regenerate slightly heavier; if it looks bold, brushy, or blocked-in, regenerate lighter with separated strokes.
- Do not place explanatory text such as "font design", "poster", or "sample" in the image.

## References

Read [references/style-guide.md](references/style-guide.md) before making nuanced style decisions, especially for Chinese, English, or mixed copy.

Read [references/prompt-recipes.md](references/prompt-recipes.md) when composing an ImageGen prompt or when the user asks for the prompt.

Treat these as negative directions:
- Too neat, smooth, and evenly aligned, with a restaurant-menu feeling.
- Too thin and consistent in stroke width, reading as a generated font.
- Too thick, black, and brush-like, with merged strokes and no lifted-pen breaks.
- Too font-like in skeleton, repeated stroke length, and shared slant center.
- Correct stroke style arranged too straight along one horizontal row.
- Excessive sandy texture that becomes louder than the letterforms.
- Uneven heights and rotations that still share one rightward structural slant.

Use the positive-reference reading in the style guide as the anchor: simple black handwritten Chinese/English, sparse white field, blunt straight strokes, visible lifted-pen construction, naive proportions, uneven character placement, and no designed calligraphy polish.
