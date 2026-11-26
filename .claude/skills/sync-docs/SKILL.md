---
name: sync-docs
description: Used when the user adds, renames, deletes or edits an item in the notebook, or says "update documents", "sync table of contents", "sync docs". Update SUMMARY.md, INDEX.md, AGENTS.md and related links at the same time, except README.md.
---

# sync-docs

After the notebook content changes, update all related documents in **one complete go**: compare all documents with the current state of the file before editing. Do not edit individual files.

## Restrictions

- Do not modify `README.md`, `AGENTS.md`, `CLAUDE.md`.
- Do not run any of these Git commands: `git commit`, `git push`, `git reset`, `git checkout`

## Steps

1. **Identify changes.** Run `git status --short` and `git diff --name-status` to see which files were added, renamed, deleted, or modified. If the user specifies a change, use that.

2. **Compare and edit at the same time:** 
- `<notebook>/SUMMARY.md` 
- Each file `NN-00-*.md` and `NN-MM-*.md` has exactly one link line. 
- Order and indentation according to chapter and section numbers; sub-section indented under its chapter. 
- Links are relative paths, using `/`. 
- The displayed text of the link matches the title `#` at the beginning of the file. 
- No links to non-existing files. 
- `INDEX.md` 
- A book-style table of contents listing every note file. No tables, no status or last-checked columns. 
- Title is `# Mục lục`. Each root folder with a `SUMMARY.md` is a notebook and gets one `##` heading with the notebook name, linking to its `SUMMARY.md`. 
- Under each heading, every `NN-00-*.md` file is `- **Chương N.** [title](path)`; every `NN-MM-*.md` file is indented under its chapter as `- N.M. [title](path)`. Numbers have no leading zeros. 
- The link text is the same as in that notebook's `SUMMARY.md`. If a file has no `#` title, use the file name without the number prefix and report it. 
- Links are relative to the repo root, using `/`. 
- Change whenever a notebook or note file is added, renamed, deleted, or retitled. 
- `AGENTS.md` 
- Only change when conventions change (naming, structure, process). Keep it short. 
- Cross-links in other sections: find links pointing to renamed or deleted files (use search by old file name) and fix.

3. **Rename the file with `git mv`** to preserve history.

4. **The "Check" line (date, version) at the top of the section:** is only updated when the user confirms the actual check. Do not manually fill in the date or version.

5. **Final recheck:** 
- All `NN-*.md` files in the notebook are in `SUMMARY.md` and in `INDEX.md`. 
- The serial number does not overlap, does not jump incorrectly. 
- All relative links in `SUMMARY.md` and `INDEX.md` point to the actual file.

## Report

End with a short paragraph: list of edited files, and if `README.md` needs to be changed, specify what needs to be changed (no self-editing).