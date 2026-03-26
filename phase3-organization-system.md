# Phase 3: iCloud Drive Organization System
*Designed for: Mariano Kemp — Fashion/Brand Design*

---

## Proposed Top-Level Folder Structure

```
iCloud Drive/
│
├── 01_Work/
│   ├── Brand-Projects/
│   │   └── [Project-Name]/
│   │       ├── Assets/
│   │       ├── Exports/
│   │       └── Docs/
│   └── Schedules/
│
├── 02_Design-Tools/
│   ├── Mockup-Packs/
│   │   ├── Seaggs-ULTIMATE/        ← single consolidated pack (deduped)
│   │   └── Seaggs-Modifier-Pack/
│   └── Templates/
│
├── 03_Assets/
│   ├── Fonts/
│   │   ├── Serif/
│   │   ├── Script/
│   │   └── Display/
│   └── Typography/
│       └── Custom-Letterforms/     ← your A-Z / 0-9 PNG+SVG set
│
├── 04_Personal/
│   ├── Resume/
│   └── Contracts-Offers/
│
└── 05_Archive/
    ├── Old-Projects/
    └── Review-Delete/              ← staging area for files to verify before deleting
```

---

## Folder Logic Explained

### 01_Work/
For active and completed professional work. Each client or brand gets its own subfolder under `Brand-Projects/`. The numbered prefix (`01_`) keeps folders in a fixed order in Finder regardless of alphabetical sorting.

- `Assets/` — source files (.ai, .eps, .png used in the project)
- `Exports/` — final deliverables (.pdf, print-ready files)
- `Docs/` — briefs, contracts, notes

### 02_Design-Tools/
Third-party resources you use in your work but didn't create — mockup packs, templates, stock assets. These are reference/tool files, not active projects.

- Keep the Seaggs pack structure as-is (it's already well-organized internally)
- Only ONE copy of each pack

### 03_Assets/
Reusable creative assets that span multiple projects.

- `Fonts/` — all .ttf, .otf, .woff files organized by style
- `Typography/Custom-Letterforms/` — your existing untitled folder contents (A-Z, a-z, 0-9 PNG+SVG)

### 04_Personal/
Non-work documents that belong to you as a person, not a project.

- `Resume/` — master + targeted versions with clear naming
- `Contracts-Offers/` — offer letters, agreements

### 05_Archive/
Low-priority or uncertain files. Nothing gets deleted without going through here first.

- `Review-Delete/` — temporary staging area for files you're not sure about (UUID files, document.pdf, etc.)
- `Old-Projects/` — completed work you want to keep but don't need active access to

---

## Naming Conventions

### Files
```
YYYY-MM-DD_Description_Version.ext

Examples:
2026-03-26_Resume-Master.pdf
2026-03-26_Resume-Kith.pdf
2025-11-15_Brand-Book-Reyna-v1.pdf
```

- Use hyphens, not spaces or underscores in descriptions
- Date prefix optional for documents, recommended for versioned files
- No ALL CAPS (except acronyms like `PDF`, `AI`)
- No special characters: no `%`, `&`, `(`, `)`, `#`

### Version Control
```
filename-v1.ai        ← working version
filename-v2.ai        ← revised
filename-FINAL.ai     ← approved, no more edits
filename-FINAL-v2.ai  ← if FINAL gets revised (this should be rare)
```

Rule: Only one FINAL per project per file type. Archive old versions into `05_Archive/Old-Projects/`.

### Folders
- Title case with hyphens: `Brand-Projects/`, `Custom-Letterforms/`
- No spaces in folder names (prevents URL-encoding issues)
- No vague names: never `folder`, `untitled`, `new`, `misc` (use `Review-Delete` as a deliberate staging area instead)

---

## Where New Files Should Go — Decision Rules

| File type | Where it goes |
|---|---|
| New client/brand work | `01_Work/Brand-Projects/[Client-Name]/` |
| Downloaded mockup pack | `02_Design-Tools/Mockup-Packs/` |
| Font download | `03_Assets/Fonts/[Style]/` |
| New resume version | `04_Personal/Resume/` |
| Contract or offer letter | `04_Personal/Contracts-Offers/` |
| Work schedule/planning doc | `01_Work/Schedules/` |
| Not sure what it is yet | `05_Archive/Review-Delete/` |

**Golden rule:** If a file doesn't have a clear home, it goes to `Review-Delete/` — never the root level.

---

## Root Level Rule

**The iCloud Drive root should always be empty.** No exceptions. If something lands there, it goes to `Review-Delete/` immediately.

---

## File Migration Map (Phase 2 → Phase 3)

| Current location | New location |
|---|---|
| `Downloads/Seaggs ULTIMATE Mockup Pack` | DELETE (exact duplicate) |
| `Downloads/Seaggs ULTIMATE Mockup Pack 2/` | `02_Design-Tools/Mockup-Packs/Seaggs-ULTIMATE/` |
| `Downloads/Seaggs Mockup Modifier Pack/` | `02_Design-Tools/Mockup-Packs/Seaggs-Modifier-Pack/` |
| `Downloads/Edwardian Script ITC/` | `03_Assets/Fonts/Script/` |
| `Downloads/canterbury/` | `03_Assets/Fonts/Serif/` |
| `Downloads/olde-english/` | `03_Assets/Fonts/Display/` |
| `BlackMetal.ttf` (root) | `03_Assets/Fonts/Display/` |
| `untitled folder/` | `03_Assets/Typography/Custom-Letterforms/` |
| `Mariano_Kemp_Resume.pdf` | `04_Personal/Resume/2026_Resume-Master.pdf` |
| `Mariano Kemp Resume(Kith).pdf` | `04_Personal/Resume/2026_Resume-Kith.pdf` |
| `Mariano Kemp Resume(CC).pdf` | `04_Personal/Resume/2026_Resume-CC.pdf` |
| `Downloads/Mariano Kemp Resume (Congruex).pdf` | `04_Personal/Resume/2026_Resume-Congruex.pdf` |
| `Offer Letter_MarianoKemp.pdf` | `04_Personal/Contracts-Offers/` |
| `PSS OFFER LETTER - Gigi Beattie 3 2.pdf` | `05_Archive/Review-Delete/` (review first) |
| `2026 Baseline Schedule Chart.png` | `01_Work/Schedules/` |
| `Elegant%2520df.*` (5 format files) | `01_Work/Brand-Projects/[rename appropriately]/` |
| `C9B08E09...df.*` (UUID series) | `05_Archive/Review-Delete/` (review + rename) |
| `document.pdf`, `Group-PDF-Export.pdf` | `05_Archive/Review-Delete/` (review first) |
| Remaining UUID `.eps` files | `05_Archive/Review-Delete/` |
