# Safety & Originality Rules

Sourced from Adobe's own contributor policy pages (fetched and read in full, last updated Jun 2026): "Common reasons for content refusal," "Intellectual property guidelines," "Content moderation," and "Quality and technical issues behind content refusal." Links at the bottom. Every prompt and every metadata row must clear these, not just general common sense.

## Absolutely Do Not (sourced, not guessed)

- **No text of any kind** — labels, numbers, readable book/document titles, legible barcode digits, UI text, watermarks, signage. Every prompt ends with `no text`. ("Uploading content with watermarks, branding, or logos" is a named refusal reason.)
- **No logos, trademarks, brand names, or identifiable product packaging.** Named refusal reason verbatim.
- **No trade dress** — this is broader than a visible logo. Adobe defines trade dress as "the visual appearance of a product or location that signifies a brand," e.g. a distinctive *shape or color alone* (their example: the brown color of UPS uniforms counts, with no logo needed). Practical rule for this skill: don't describe a giant object with a distinctive real-brand silhouette (a cola-bottle contour, a specific sneaker's stripe pattern, a phone shaped exactly like a known model) even unbranded — genericize the shape, not just remove the logo.
- **Commercial products with distinctive designs as the main subject** (toys, fashion items, electronics, designer furniture) are a named refusal reason on their own, independent of trademark/logo. Keep hero objects generic-category (a generic laptop, a generic sneaker) not a specific recognizable product design.
- **No landmarks or monuments** — Adobe states some "cannot be accepted, even with releases." Treat landmarks as a hard no, not a "needs a release" case.
- **No modern architecture with a unique/recognizable design as the primary focus** without a release — simplest fix: never make a building/structure the hero subject at all in this portfolio's formula.
- **No copyrighted works by others** — art, sculptures, street art, illustrations, fonts, graphic elements. If a prompt needs "a painting" or "artwork" as a prop (e.g. an artist character), keep it generically abstract, never evocative of a specific real painting/style.
- **No real or identifiable people, no celebrity/public-figure likeness.** Characters stay generic flat-cartoon with non-specific faces.
- **No AI content that mimics the style of a known artist or brand** — do not write "in the style of [artist]" in any prompt, and do not name a real brand/product anywhere in a prompt, title, or keyword list, even to "increase search visibility."
- **No depiction of a newsworthy event, and no government agency names** anywhere in title/keywords/prompt — both are named non-compliance reasons.
- **No hateful, defamatory, or misleading content**, and no false/misleading attributions in metadata.

## Generative AI Specific Rules

- Every asset in this workflow is AI-generated, so the **"Created using generative AI tools" checkbox must be enabled for every single submission** in the Contributor Portal at upload time (this is a portal UI action, not a CSV column — the bulk metadata CSV schema used in this skill has no field for it). Forgetting to check it, or checking it on non-AI content, is itself a named refusal reason ("mislabeling generative AI submissions").
- Do not write prompts "referring to or based on artists, real known people, fictional characters, places, or property" unless rights are held — this specifically includes fictional/copyrighted characters, not just real people.
- Common generative-AI-specific rejection reasons to watch for in the actual generated output before delivery: anatomical inaccuracies or malformed objects (extra/missing fingers, warped hands), surreal or distorted results, unrealistic shadows/depth/lighting that don't fit the subject, visible render artifacts.

## Illustration & Vector-Specific Rejection Reasons (directly relevant to this skill's output)

- Illustration quality issues named by Adobe: **messy paths or unfinished strokes, artifacts from auto-tracing or poor vectorization, jagged or pixelated edges.**
- Vector quality issues named by Adobe: ungrouped elements, **open pathways** (every filled shape's path must be closed), technical errors in layers/paths, not fully scalable/editable, **artboard must be at least 15MP.**
- Adobe's own guidance explicitly says to **"avoid auto-tracing complex graphics"** and prefer "clean, simple hand-drawn paths" for vector submissions. This directly bears on the vectorize pipeline (`vectorize.sh` / the `vectorly` app) — auto-traced SVGs from a busy/detailed source image are exactly the failure mode Adobe calls out. Keep the source illustration's shape count low and regions large/flat (see `prompt-template.md`'s vector-friendly constraints) so the traced result reads as clean vector work, not obvious auto-trace noise — and treat the app's path-simplification/cleanup pass (fewer nodes, closed paths, no stray raster) as a submission-quality requirement, not a nice-to-have.

## Similar-Content Rejection (applies within AND across batches)

Named refusal reason: "similar content already exists in the Adobe Stock collection," with named failure patterns — repetitive angles/poses, slight color/zoom variations, minor retouching, bulk uploads with little differentiation. This is a real risk for a house-style portfolio that deliberately repeats a formula 26+ times:

1. Within one batch: never repeat an object or profession (already covered below).
2. **Across batches**: before finalizing a new batch's rotation list, skim the object/profession lists of the 2-3 most recently shipped sibling batches (same style family) and avoid reusing the same pairing again.
3. Vary composition, not just subject — camera angle, character pose, and object orientation should not be identical copy-paste across every asset in the whole portfolio, only within-family consistent (see `style-dna.md`).

## Category-Safe Object Pool

Safe default giant-object categories: fruits/vegetables, everyday food dishes, generic hand tools, generic machines/vehicles, generic office objects (magnifying glass, clipboard, hard hat), abstract symbols (gear, chain link, lightbulb, GPS pin, arrow). Avoid anything that requires depicting a specific real product's distinctive design (see trade dress above), a real building, or real artwork.

## Keeping 20 Assets Feeling Distinct (Anti-Repetition)

1. No two rows in a batch share the same object.
2. No two rows share the same profession/subject (Style A) or equipment (Style B).
3. Vary the action verb row to row (holding / examining / stirring / carrying / leaning on / lifting / cracking / peeling / pushing / rolling) — don't default every row to the same verb.
4. When a new batch is a close sibling of a past one, check the earlier batch's CSV and don't duplicate its object list.
5. Sanity check: could you swap two rows' objects and get an equally valid pairing? If every pairing feels interchangeable, tie each object back to something meaningfully associated with its subject.

## Judgment Check

If removing the giant object would leave the row's Title/Keywords making just as much sense, the object isn't earning its place — pick a more specific, more visually distinct one.

## Sources

- [Common reasons for content refusal](https://helpx.adobe.com/stock/contributor/content-moderation/common-reasons-content-refusal.html) — last updated Jun 11, 2026
- [Adobe Stock intellectual property guidelines](https://helpx.adobe.com/stock/contributor/help/ip-guidelines.html) — last updated Jun 12, 2026
- [Content moderation in Adobe Stock](https://helpx.adobe.com/stock/contributor/content-moderation/content-moderation.html) — last updated Jun 11, 2026
- [Quality and technical issues behind content refusal](https://helpx.adobe.com/stock/contributor/content-moderation/quality-technical-issues-content-refusal.html) — last updated Jun 11, 2026
