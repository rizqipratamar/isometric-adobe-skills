# CSV Metadata Reference

## Schema

Header row, always exactly:

```csv
Filename,Title,Keywords,Category,Releases
```

- **Filename**: `<filename_prefix>_<NN>.jpeg` — zero-padded two digits, sequential from 01. **Always `.jpeg`**, never `.jpg`. Every generator (Firefly/MJ) in this workflow outputs `.jpeg` on disk; writing `.jpg` in the CSV just creates a mismatch someone has to fix by hand later (it happened on every one of the ~10 most recent batches). Write it right the first time.
- **Title**: one sentence, `Isometric illustration of ...`, mirrors the prompt's subject+action+object, no trailing period, no quotes, no brand/text mentions.
- **Keywords**: comma-separated, lowercase, ~25-30 total tokens = 6-9 **asset-specific** concept words + the theme's **generic tail** (below). Asset-specific words go first, tail goes last, in that fixed order, every row in the batch.
- **Category**: single Adobe Stock numeric category ID (see below).
- **Releases**: leave blank. Nothing in these assets requires a model/property release (no real people, no recognizable private property/trademarks in frame).

## Generic Tail Library (reuse verbatim for a matching theme family)

**People + food/wellness themes** (e.g. HealthyWorker series):
```
isometric, flat, vector, cartoon, illustration, isolated, white background, professional, 3d, clean, modern, people, characters, generative ai
```
prefixed with a wellness-specific phrase before it, e.g. `workplace wellness, healthy eating, employee health, occupational health, diet, nutrition, healthy food,`

**People + generic business/education/process themes**:
```
isometric, flat, vector, cartoon, illustration, isolated, white background, professional, 3d, clean, modern, people, characters, generative ai
```
(same tail — only the theme-specific keywords before it change, e.g. education adds `education, school, university, student, learning, study, classroom, academic, teaching,` before the tail)

**Object-only themes** — same tail shape but swap `cartoon` → drop, add `no people`, and prepend the domain words:
```
[domain words e.g. "supply chain, logistics, transport, distribution, warehouse, object,"] isometric, flat, vector, illustration, isolated, white background, professional, 3d, clean, modern, no people, generative ai
```

Domain-word sets already in use — reuse the matching one, or compose a new one the same way (3-9 short domain nouns) for a new Objects theme:

| Theme family | Domain words |
|---|---|
| Supply Chain (process, w/ people) | `supply chain, logistics, business` |
| Supply Chain Objects | `supply chain, logistics, object, equipment, transportation, cargo, freight, inventory` |
| Supply Chain Variative | `supply chain, logistics, transport, distribution, warehouse, object` |
| Tech/IT Objects | `information technology, tech, computer, object, equipment, hardware, network, software` |
| Construction Objects | `construction, architecture, building, equipment, object` |
| Agriculture/Livestock Objects | `agriculture, livestock, farming, industry, equipment, object` |
| Packaging/Warehouse | `packaging, warehouse, packing, logistics, box, object` |
| Food Industry Objects | `restaurant, food industry, cooking, culinary, equipment, object` |

## Category IDs — Observed Usage in This Portfolio

These are the IDs actually used across 26 shipped batches, grouped by theme family. **Caveat**: at least one mapping looks inconsistent with Adobe's commonly documented category list (Education and some lighter Construction-object rows both used `4`, which doesn't obviously match either theme under the standard "4 = Drinks" mapping) — before final submission, cross-check the current category ID list in Adobe Stock Contributor's own CSV template/help page rather than trusting this table blindly for a brand-new theme.

| Category ID | Used for (in this portfolio) |
|---|---|
| 3 | Business / office / HR / legal / proptech / supply-chain process themes |
| 4 | Education activities; lighter construction objects (blueprints, hand tools, models) — verify before reuse |
| 7 | Food & drink, healthy-food-with-worker themes, food industry objects |
| 10 | Industry / heavy machinery / K3LH safety / warehouse & construction equipment |
| 16 | Science / preventive health / digital healthcare / agri-tech |
| 18 | Sports |
| 19 | Technology / IT objects |

For a new theme, match it to the closest existing family above. If genuinely novel (not a fit for any row here), ask the user which ID to use rather than guessing, since a wrong category can get an asset miscategorized or rejected.

## Filename Prefix Convention

Short, snake_case, theme-descriptive, matches across every row: `worker_food`, `edu_activity`, `supply_chain` → `sc_object` / `sc_var_object`, `tech_object`, `const_object`, `agri_object`, `pack_object`, `food_object`. Pick something in that same style for a new theme (domain + `_object` if it's an Objects set, or domain + a short noun if it's a Character+Object set).
