# Phase 5: Maintenance System
*iCloud Drive — Mariano Kemp*

---

## The Core Rule (Memorize This One Thing)

> **If you don't know where a file goes in 10 seconds, it goes to `05_Archive/Review-Delete/`. Never the root.**

Everything else flows from this.

---

## Monthly Cleanup Routine (15 minutes, first of each month)

### Step 1 — Clear the Root (2 min)
Open Finder → iCloud Drive. The root should be empty. If anything is sitting loose, move it to its home folder or `05_Archive/Review-Delete/`.

### Step 2 — Process Review-Delete (5 min)
Open `05_Archive/Review-Delete/`. For each file, ask: do I recognize it? Is it useful?
- Yes → move it to its proper folder
- No / not needed → move to Trash

### Step 3 — Deduplicate Resumes (2 min)
Open `04_Personal/Resume/`. Make sure there's only one master and clearly named targeted versions. Archive any outdated ones to `05_Archive/Old-Projects/`.

### Step 4 — Scan for iCloud stragglers (2 min)
In Finder's iCloud Drive sidebar, look for any new auto-created folders (apps sometimes drop folders at the root). Move anything that appeared to the right home.

### Step 5 — Empty Trash (1 min)
Only after you've confirmed Review-Delete is clean. Right-click Trash → Empty Trash.

### Step 6 — Quick gut check (3 min)
Glance at `01_Work/Brand-Projects/`. Archive any completed project folders to `05_Archive/Old-Projects/` so active projects stay easy to find.

---

## Rules for Saving New Files

| Situation | Rule |
|---|---|
| Saving from Illustrator / Photoshop | Save directly into `01_Work/Brand-Projects/[Client]/Assets/` — never the Desktop or root |
| Exporting a final PDF or PNG | Save to `01_Work/Brand-Projects/[Client]/Exports/` |
| Downloading a new mockup pack | Unzip it directly into `02_Design-Tools/Mockup-Packs/[Pack-Name]/` |
| Downloading a font | Drop it into `03_Assets/Fonts/[Script or Serif or Display]/` |
| Saving a new resume version | `04_Personal/Resume/` with a date-prefixed name |
| Anything uncertain | `05_Archive/Review-Delete/` — process it at next monthly cleanup |

**Naming rule on save:** `YYYY-MM_Description-v1.ext` — date first, hyphens not spaces, no special characters.

---

## Automation Opportunities

### 1. Finder Smart Folder — "New Root Clutter"
Catch files that land at the iCloud root automatically.

**How to set up:**
1. Open Finder → File → New Smart Folder
2. Click the `+` button, set: **Location is** `iCloud Drive`
3. Add rule: **Kind is not Folder**
4. Add rule: **Folder path does not contain** `/01_Work/` (repeat for each of your 5 top folders)
5. Save as "iCloud Root Check" in the sidebar

This smart folder will always show you any files living outside your structure.

---

### 2. Finder Smart Folder — "Old Files to Review"
Surfaces files not opened in 6+ months.

**How to set up:**
1. New Smart Folder → search iCloud Drive
2. Add rule: **Last opened date is before** [rolling 6 months]
3. Save as "Files Not Opened in 6 Months"

Run this quarterly to catch things to archive.

---

### 3. Finder Tags — Color Code by Status
Use macOS tags to track file status without renaming:

| Tag | Color | Meaning |
|---|---|---|
| Active | Green | Currently in use on a project |
| Review | Yellow | Needs attention / not sure what it is |
| Archive | Gray | Done, keeping for records |
| Delete | Red | Marked for removal at next cleanup |

**How to tag:** Right-click any file → Tags → choose color.

---

### 4. macOS Shortcuts Automation (Optional, Advanced)
Create a Shortcut that runs on a schedule to remind you to do your monthly cleanup:

1. Open the **Shortcuts** app
2. New Shortcut → Add Action → **Show Notification**
3. Message: "Time for your monthly iCloud cleanup — 15 minutes"
4. Add **Run Shortcut** → set to repeat on the 1st of each month
5. Name it "iCloud Monthly Cleanup Reminder"

---

## Rules for Version Control Going Forward

| Scenario | What to do |
|---|---|
| Starting a new version of a file | Duplicate it, rename with `-v2`, keep both until client approves |
| Client approves a version | Rename it to `-FINAL`, move older versions to `Old-Projects/` |
| Exporting for print/delivery | Always export to `Exports/` subfolder, never overwrite the source `.ai` |
| File gets revised after FINAL | Name it `-FINAL-v2` — never reuse the FINAL name for a different version |

**One rule above all:** Only one file in any project folder should be named `FINAL` per format.

---

## Quick-Reference Card

```
iCloud Drive/
├── 01_Work/          ← Active client work
│   ├── Brand-Projects/[Client]/
│   │   ├── Assets/   ← .ai, .eps source files
│   │   ├── Exports/  ← .pdf, .png deliverables
│   │   └── Docs/     ← briefs, notes
│   └── Schedules/
├── 02_Design-Tools/  ← Mockup packs, templates
├── 03_Assets/        ← Fonts, typography, reusables
├── 04_Personal/      ← Resumes, contracts
└── 05_Archive/       ← Old projects, review queue

MONTHLY: Clear root → process Review-Delete → archive done projects → empty Trash
NAMING:  YYYY-MM_Description-v1.ext  (hyphens, no spaces, no special chars)
GOLDEN RULE: Unsure where it goes? → 05_Archive/Review-Delete/
```
