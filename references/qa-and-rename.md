# QA Checklist & Batch Rename/Verify Procedure

## Pre-Delivery QA Checklist

Before telling the user a batch (prompts or CSV) is ready:

- [ ] Every prompt ends with `no text`.
- [ ] No landmark, brand/logo, real person, or copyrighted character described anywhere.
- [ ] No two rows in the batch share the same giant object/equipment.
- [ ] No two rows share the same profession/subject (Style A) or same equipment type (Style B).
- [ ] Sentence architecture (prompt shape) is identical across all rows in the batch.
- [ ] CSV header is exactly `Filename,Title,Keywords,Category,Releases`.
- [ ] Every Filename ends `.jpeg` (not `.jpg`).
- [ ] Keywords follow: asset-specific words first, theme generic tail last, same tail across the whole batch.
- [ ] Category ID matches an existing sibling theme, or was confirmed with the user if novel.
- [ ] Releases column is blank.
- [ ] No prompt references a real artist's style, a real brand/product, a landmark, or a fictional/copyrighted character (see `safety-originality.md`, sourced from Adobe's own IP guidelines).
- [ ] Reminded the user: tick "Created using generative AI tools" per-asset in the Contributor Portal (not a CSV field) before submitting.
- [ ] If submitting as vector: artboard ≥15MP, all paths closed, no embedded raster, and the source image was generated flat/low-gradient enough that the auto-trace doesn't read as messy auto-trace artifacts (a named Adobe vector rejection reason).

## Batch Rename & Verify Procedure (after images are generated)

Generated filenames from Firefly/MJ are messy auto-names (e.g. `Yellow_forklift_carrying_boxes_2K_202607160923.jpeg`) and their on-disk order does **not** reliably match CSV row order. Match by content, never by position.

Steps:

1. **List disk files with Python, not shell globbing.** Generated filenames often contain a Unicode ellipsis (`…`) that truncates or mis-globs in some shells.
   ```python
   import os
   files = [f for f in os.listdir(folder) if f.endswith('.jpeg')]
   ```
2. **Read the CSV**, get the ordered list of target filenames (row order = intended sequence 01..NN).
3. **Build a mapping** of CSV row number → a short unique prefix/substring from the matching disk filename, by reading each row's Title/Keywords and finding the disk file whose auto-generated name clearly describes the same subject+object. Do this by inspection — read the two lists side by side, don't assume alphabetical/chronological order lines up with CSV order (it usually doesn't, since generation order in a tool session isn't the same as the CSV's thematic ordering).
4. **If file count ≠ CSV row count**, or a row has no obvious match, or two rows seem to match the same file: stop and ask the user rather than guessing, forcing a rename, or dropping/inventing a row. Report exactly which rows/files are unresolved.
5. **Rename** each matched file to `<filename_prefix>_<NN>.jpeg` using `os.rename`.
6. **Fix the CSV extension** if it still says `.jpg`: read all rows, replace `.jpg` → `.jpeg` in the Filename column only, rewrite the CSV.
7. **Verify** with a hard assertion, not a visual skim:
   ```python
   csv_names = {row[0] for row in rows[1:] if row}
   disk_names = {f for f in os.listdir(folder) if f.endswith('.jpeg')}
   assert csv_names == disk_names, csv_names ^ disk_names
   ```
   Report the mismatch set to the user if it fails — do not silently proceed.
8. If the user later drops in **replacement files** for a batch already renamed (newer timestamps, same content), re-run the same mapping — `os.rename` is a no-op-safe if source == destination, so only files that actually changed need re-renaming.
9. If two files for the same concept look near-identical but aren't byte-identical (checked via checksum), don't discard either silently — move the extra one to a `_duplicates/` subfolder and tell the user, so nothing gets lost.

## Delivery Report Shape

After a full batch cycle, report:

- Theme name, style used (A/B), asset count.
- How many files renamed, to what pattern.
- Whether the CSV extension needed fixing.
- Any unresolved mismatches (should be zero if the assert above passed).
- Reminder if category IDs were guessed and should be double-checked before Adobe Stock submission.
