---
name: adobe-stock-isometric
description: Plan and produce Adobe Stock isometric illustration batches in the user's established house style — mini flat-cartoon characters with a giant central object, or object-only technical isometric icons. Use when the user asks to create a new Adobe Stock batch/theme, generate generative-AI prompts for stock illustrations, write the matching metadata CSV (Filename/Title/Keywords/Category/Releases), or rename/verify a folder of generated images against its CSV. Triggers on "batch baru", "bikin prompt adobe stock", "isometric asset", "giant object formula", "workplace wellness style", or a Batch N folder + CSV.
---

# Adobe Stock Isometric Asset Batches

## Core Positioning

The user runs a recurring content line on Adobe Stock: themed sets of 20 (sometimes 15/30) isometric illustrations, each with a matching metadata CSV, generated externally (Midjourney / Adobe Firefly) then dropped into a `Batch N/` folder next to its CSV. Every batch must be 100% copyright-safe, textless, and visually consistent with ~26 prior batches already selling.

This skill's job is the parts around the actual pixel generation: concept design, prompt writing, metadata authoring, and post-generation file/CSV reconciliation. It does not generate images itself (no image-gen tool is assumed available) — it produces prompts the user runs in Midjourney/Firefly, then organizes what comes back.

## Read These References First

Read only what the current step needs, not all at once:

- `references/style-dna.md` — the two house styles (Character+Object, Object-only), colors, composition ratios, hard taboos.
- `references/safety-originality.md` — no-text/no-landmark/no-copyright rules and how to keep 20 assets in one theme from feeling repetitive.
- `references/prompt-template.md` — exact prompt sentence structure for both styles, plus Midjourney/Firefly parameters.
- `references/csv-metadata.md` — CSV schema, keyword-tail library per theme family, category ID notes, filename convention.
- `references/qa-and-rename.md` — pre-delivery checklist and the batch rename/verify script pattern.

## Workflow

### 1. Establish the Theme

Ask (or infer from the user's request) three things if not given:

- **Theme/domain**: a profession cluster, an object/equipment cluster, or a process (e.g. "healthy worker", "construction objects", "supply chain variative").
- **Style**: Character+Object (2 mini characters flat-cartoon + giant object) or Object-only (single hero object, technical isometric, no people). See `references/style-dna.md` for how to pick.
- **Count**: default 20 unless the user says otherwise.

Pick a `filename_prefix` for the batch (snake_case, short, e.g. `worker_food`, `tech_object`, `sc_var_object`) — this is what every asset filename and CSV row will use.

### 2. Build the Rotation List

For Character+Object themes: rotate one distinct profession × one distinct object per row (never repeat either within the batch). For Object-only themes: rotate one distinct piece of equipment/object per row within the domain.

Check `references/safety-originality.md` for the object pool and the anti-repetition rule before finalizing the list — this is what keeps 20 assets from reading as the same asset re-skinned.

### 3. Write Prompts

Use the exact templates in `references/prompt-template.md`. One prompt per row, one sentence, following the established sentence shape the user already uses (`"3D isometric illustration of [subjects] [action] a giant [object] in the center, [concept keywords], [N] characters, flat vector cartoon style, flat solid colors, no gradients, bold clean outlines, ..., purely isolated on a solid white background, no text."` or the Object-only equivalent). Do not vary the sentence architecture between rows in the same batch — consistency across the batch is the point.

Every prompt must satisfy both the vector-friendly constraints (`prompt-template.md`) — since every asset gets auto-traced to SVG afterward and Adobe explicitly rejects vector submissions for auto-trace artifacts — and the sourced Adobe Stock policy rules (`references/safety-originality.md`): no text/logo/trademark/trade-dress, no landmarks, no named artists/brands/characters, no distinctive-real-product silhouettes.

Present prompts to the user as a numbered list they can paste into Midjourney/Firefly. Include the suggested tool parameters from the reference (e.g. `--v 6.0 --stylize 50 --no gradient, glow, text, watermark, logo, blur, texture`).

### 4. Write the Metadata CSV

Build `Adobe_Stock_Metadata_Isometric_<ThemeName>_<Count>.csv` with header `Filename,Title,Keywords,Category,Releases`, following `references/csv-metadata.md`:

- Filename: `<filename_prefix>_<NN>.jpeg` — **use `.jpeg`, never `.jpg`**. Every past batch generated `.jpg` in the CSV and `.jpeg` on disk, and every single one needed a manual fix. Skip that mistake going forward.
- Title: one sentence, `Isometric illustration of ...`, no punctuation at the end, no quotes.
- Keywords: 6-9 asset-specific concept words, then the theme's generic tail (see reference for the tail library — reuse an existing tail if the new theme is a close sibling of a past one, e.g. another "_Objects" set).
- Category: pick from the categories already used for sibling themes in `references/csv-metadata.md`. Flag to the user that category IDs should be double-checked against Adobe Stock's current contributor category list before final submission — this portfolio's own history has at least one inconsistent mapping (see reference note).
- Releases: leave blank (no real people/property/trademarks in frame, so no release needed).

Remind the user of two things the CSV itself can't encode, from `references/safety-originality.md`:
- The **"Created using generative AI tools"** checkbox must be ticked per-asset in the Contributor Portal at upload time — it's a portal UI action, not a CSV field, and mislabeling it (forgetting it, or ticking it on non-AI content) is on its own a named Adobe rejection reason.
- If submitting the SVG as a **vector** (not the raster illustration), Adobe requires the artboard be **at least 15MP**, all shape paths **closed**, and no embedded raster remnants — check this after the vectorize pipeline runs, before upload.

### 5. Organize & Verify (once the user has generated images)

When the user says a batch folder now has generated images to match against the CSV:

1. List actual files on disk (`os.listdir`, not shell globbing — generated filenames often contain non-ASCII ellipsis `…` that shells mis-handle).
2. Read the CSV and get the ordered list of target filenames.
3. Match each target row to exactly one disk file by content (profession/object keywords in the messy auto-generated name), never by position/order alone — Firefly/MJ output order does not reliably match CSV row order.
4. Rename each matched file to its CSV filename.
5. If the CSV also still says `.jpg`, batch-replace to `.jpeg` in the CSV (see step 4 above) rather than renaming files to `.jpg`.
6. **Assert** `set(csv_filenames) == set(disk_filenames)` after renaming. If it doesn't match, do not guess — tell the user exactly which rows are missing a file or which files are unmatched/duplicates, and ask how to proceed (do not silently drop CSV rows or invent files).

Full procedure and a ready-to-adapt script pattern: `references/qa-and-rename.md`.

### 6. Final QA

Before telling the user the batch is done, run the checklist in `references/qa-and-rename.md`. Report: how many assets, theme, style used, save paths, and any rows/files that still need attention.

## Output Tone

Keep pre-generation output to the prompt list and a one-line theme summary — no essays about why the formula works. Post-generation delivery: file counts, what got renamed, and any mismatches found. Let the checklist do the QA talking, not prose.
