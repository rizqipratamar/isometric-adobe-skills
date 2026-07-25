# Prompt Templates

One prompt per asset. Do not combine multiple concepts into one prompt. Keep the sentence architecture identical across every row in a batch — only the nouns/verbs change.

## Vector-Friendly Generation Constraints (apply to every prompt, both styles)

Every asset in this workflow gets run through the JPEG→SVG vectorize pipeline (`vectorize.sh` / the `vectorly` app: AI upscale → mean-shift flatten → vtracer). Adobe Stock also explicitly lists "artifacts from auto-tracing," "jagged or pixelated edges," and "messy paths" as illustration/vector rejection reasons — so a source image that vectorizes cleanly isn't just convenient, it's a submission-quality requirement. Bias every prompt toward:

- **Flat, solid color fills.** No gradients, no soft airbrushed shading, no glow/neon, no drop shadows, no ambient occlusion. Gradients force vtracer into far more path nodes per region (fights `color_precision 7` / `gradient_step 16`) and reads as "auto-traced" noise once vectorized.
- **A limited, high-contrast palette** — aim for roughly 8-16 distinct flat colors per image. Adjacent shapes should differ clearly in value/hue, not sit at two close-but-different mid-tones (those get merged or speckle-filtered unpredictably at `filter_speckle 16`).
- **Bold, uniform-width outlines**, not fine hairlines or dense cross-hatching. Thin detail below roughly 2% of canvas size tends to vanish or mangle after the 4x upscale + mean-shift flatten + `corner_threshold 60` / `segment_length 10` trace settings.
- **No photographic texture, no film grain, no paper texture, no soft blur.** Keep edges crisp — the source is already going through an AI upscale specifically to manufacture crisp edges from JPEG noise; don't fight it by asking for a soft/painterly render.
- **Simple, non-overlapping shape counts.** A subject built from fewer, larger flat regions traces into clean closed paths; a subject with dozens of tiny overlapping details traces into an illegible mess of ungrouped slivers (a named Adobe vector-rejection reason).
- Add this clause to the end of every prompt, right before `no text`: `flat solid colors, no gradients, no glow, bold clean outlines, crisp edges, limited color palette`.

## Style A — Character + Giant Object

```text
3D isometric illustration of [one or two] [profession/subject] in [distinctive attire/uniform] [action verb]-ing a giant [object] in the center, [2-4 word concept/benefit phrase] concept, [N] characters, flat vector cartoon style, minimal objects, flat solid colors, no gradients, bold clean outlines, purely isolated on a solid white background, no text.
```

Worked examples (from the user's own established voice — match this register):

```text
3D isometric illustration of two office workers in smart business suits happily eating and leaning against a giant fresh red apple in the center, corporate workplace wellness healthy snack concept, 2 characters, flat vector cartoon style, minimal objects, flat solid colors, no gradients, bold clean outlines, purely isolated on a solid white background, no text.

3D isometric illustration of two firefighters in full protective uniform using a large spoon to stir a giant bowl of warm oatmeal in the center, first responder stamina and heart health complex carbs concept, 2 characters, flat vector cartoon style, flat solid colors, no gradients, bold clean outlines, purely isolated on a solid white background, no text.

3D isometric illustration of two chefs in white aprons and chef hats proudly presenting a giant wooden bowl filled with healthy quinoa grain in the center, culinary staff protein source and superfood cooking concept, 2 characters, flat vector cartoon style, flat solid colors, no gradients, bold clean outlines, purely isolated on a solid white background, no text.
```

## Style B — Object-only Technical Isometric

```text
3D isometric illustration of [a/an] [specific object/machine], with [1-2 defining visual details], [industry/context] equipment concept, no people, flat vector isometric style, single object, flat solid colors, no gradients, no glow, bold clean outlines, purely isolated on a solid white background, no text.
```

Worked example pattern (matching the tone of shipped Objects batches):

```text
3D isometric illustration of a heavy yellow excavator digger machine with an articulated hydraulic arm, construction earthmoving equipment concept, no people, flat vector isometric style, single object, flat solid colors, no gradients, bold clean outlines, purely isolated on a solid white background, no text.

3D isometric illustration of a wireless wifi router with simple flat signal wave arcs, home networking equipment concept, no people, flat vector isometric style, single object, flat solid colors, no gradients, no glow, bold clean outlines, purely isolated on a solid white background, no text.
```

Avoid the "neon glow" treatment some past tech-object assets used (e.g. a glowing cyber-security shield) — it looks distinct from the rest of the portfolio and produces heavy soft gradients that vtracer struggles to trace cleanly. Flat solid color signal/light motifs (e.g. simple flat-colored arcs or a solid-fill bulb glyph) communicate "digital/tech" without the gradient.

## Tool Parameters

- **Midjourney**: append `--v 6.0 --stylize 50 --no gradient, glow, text, watermark, logo, blur, texture` (low stylize keeps it close to the flat/technical look instead of MJ's default painterly drift; the `--no` list is a real MJ negative-prompt parameter and directly enforces the vector-friendly constraints above). Add `--ar 16:9` only if a wide asset is wanted; default square/portrait is fine for isolated single-subject icons.
- **Adobe Firefly**: use Style = "Illustration" (or "Line Art" for Style B objects), Effects = none, Content Type = Art, Background = keep default white by describing it in-prompt as done above (Firefly has no explicit background-lock parameter, so the in-prompt "purely isolated on a solid white background" carries the weight).

## Edit / Fix Prompts (when a generated asset needs a local fix, not a full regenerate)

```text
Edit the provided image. Remove only [specific unwanted element — stray text/watermark/extra prop] and fill that area with the same clean white background matching the surroundings. Preserve everything else exactly: character(s), object, pose, line style, composition, and image quality. Do not add any new text or objects.
```
