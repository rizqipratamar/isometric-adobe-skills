# Style DNA

Two house styles observed and confirmed across 26 shipped batches. Pick one per batch — never mix both within the same theme.

## Style A — Character + Giant Object

Used for profession/activity themes (worker series, education activities, supply-chain process series).

- 1-2 small flat-cartoon characters in a clearly readable uniform/attire (chef, doctor, construction worker, teacher, etc.).
- One giant central object — almost always food, a tool, or a simple symbolic prop (magnifying glass, hard hat, chain link, checklist).
- Characters interact physically and simply with the object (leaning on it, holding it, presenting it, examining it) — never posed separately from it.
- Rendering: flat-vector cartoon, friendly proportions (like typical "flat corporate illustration" packs, e.g. Storyset/unDraw style), not a rigid CAD-isometric grid. Faces are simple, generic, non-specific — never resembling a real or identifiable person.
- **Default to flat solid color fills, not soft gradient shading.** Earlier batches used light gradient shading on rounded shapes, which reads fine on its own but fights the JPEG→SVG vectorize pipeline every asset goes through afterward (gradients trace into far more path nodes and read as auto-trace noise — see `prompt-template.md`'s Vector-Friendly Generation Constraints and `qa-and-rename.md`). Going forward, bias new batches toward flat color with minimal/no gradient; treat soft shading as a legacy trait to phase out, not a requirement to preserve.
- Minimal secondary props allowed (e.g. a spatula, a spice bowl) only if they reinforce the same object's story — do not clutter.
- Canvas: subject group centered, generous white space around it, no ground shadow beyond a soft contact shadow.

## Style B — Object-only Technical Isometric

Used for "_Objects" equipment/hardware themes (tech, construction, supply chain, agriculture, packaging, food-industry equipment).

- Exactly one hero object/machine, no people.
- True isometric projection (consistent axonometric angle across the whole batch), crisp thin black outlines, flat solid color fills.
- Default to flat solid colors, no gradients/glow/neon unless the user explicitly wants a "digital/tech" variant for that specific theme — glow effects break visual consistency with the rest of the portfolio, so treat them as an opt-in exception, not the default (a past tech-object asset used a neon glow shield and reads differently from the rest of the set; don't repeat that unless asked).
- Object occupies the visual center, isolated, no scene/environment behind it.

## Shared Across Both Styles

- Pure white background. No paper texture, no gradients on the background, no vignette, no floor/shadow scene.
- No text anywhere in the image (see `safety-originality.md`).
- Subject occupies roughly 50-70% of canvas — bigger than a typical icon, but with clear breathing room on all sides for stock buyers to crop/place text themselves.
- Consistent line weight and color saturation across an entire batch — a buyer should be able to tell all 20 assets in one theme belong to the same set at a glance.
- One asset = one clear concept. No compound scenes, no multi-panel layouts, no side-by-side comparisons.

## Picking a Style for a New Theme

- Theme is about a profession, a workplace activity, or "people doing X" → Style A.
- Theme is about equipment, tools, machinery, or "things" with no implied actor → Style B.
- If the theme reasonably fits either (e.g. a process theme like "supply chain"), Style A if the CSV/title language centers on workers ("couriers", "warehouse workers"), Style B if it centers on the objects themselves ("forklift", "RFID tag").
