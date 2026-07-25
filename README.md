# Adobe Stock Isometric Skill

A Claude Code skill for producing themed batches of isometric stock illustrations — concept design, detailed generation prompts, and Adobe Stock metadata CSVs — in a consistent, copyright-safe house style.

## What it does

Given a theme (a profession cluster, an object/equipment cluster, or a process), the skill:

1. Picks one of two established house styles:
   - **Character + Giant Object** — one or two mini flat-cartoon characters interacting with a giant central object (a profession paired with a symbolic/food/tool object).
   - **Object-only Technical Isometric** — a single hero object/machine, no people, crisp isometric line art.
2. Builds a 20-item rotation list (unique profession/object pairing per row, no repeats) using the anti-repetition and copyright-safety rules in `references/safety-originality.md` — sourced directly from Adobe Stock's own contributor policy pages (trademark/trade-dress rules, generative-AI disclosure requirements, vector/illustration rejection reasons).
3. Writes one detailed generation prompt per row (`references/prompt-template.md`), biased toward flat solid colors, limited palette, and bold clean outlines specifically so the output vectorizes cleanly (Adobe explicitly lists "auto-trace artifacts" and "messy paths" as vector rejection reasons).
4. Writes the matching `Filename,Title,Keywords,Category,Releases` metadata CSV (`references/csv-metadata.md`), reusing keyword-tail conventions and category IDs from prior sibling batches.
5. After the user generates images externally (Midjourney / Adobe Firefly) and drops them in a batch folder, matches and renames the messy auto-generated filenames to the CSV's filenames, and verifies `set(csv_filenames) == set(disk_filenames)` before calling the batch done (`references/qa-and-rename.md`).

It does not generate images itself — it produces the prompts and organizes what comes back.

## Project structure

```
SKILL.md                          # full workflow instructions
references/
  style-dna.md                    # the two house styles: colors, composition, taboos
  safety-originality.md           # Adobe Stock policy rules (sourced) + anti-repetition rules
  prompt-template.md              # exact prompt sentence templates + tool params
  csv-metadata.md                 # CSV schema, keyword-tail library, category ID notes
  qa-and-rename.md                # pre-delivery checklist + batch rename/verify procedure
```

## Usage

Install into `~/.claude/skills/adobe-stock-isometric/` (or a project's `.claude/skills/`) and invoke via `/adobe-stock-isometric`, or just describe the task — the skill's description triggers on requests like "bikin batch baru tema X", "generate Adobe Stock prompts", or pointing at an existing `Batch N/` folder + CSV.

## License

MIT — see [LICENSE](LICENSE).
