# AGENTS.md

This file provides guidance to AI coding agents when working with this repository.

## What this repo is

A Markdown-only programming handbook. There is no code, build, lint, or test tooling. The content is written in Vietnamese, so write new notes in Vietnamese. `README.md` is the source of truth for structure and conventions.

`README.md` describes the target layout, which may be only partly present on disk. Always check what exists on disk before linking to it.

## Structure

- Each root folder is a standalone handbook for one technology stack.
- `commons/` holds material shared by all stacks. A stack handbook records only what differs and links to `commons/` or another handbook instead of copying it.
- `INDEX.md` at the root is where a reader picks a handbook by project type.
- Each handbook's `SUMMARY.md` is its table of contents and defines the reading order.

Inside a handbook, files are flat and numbered by chapter and section:

- `NN-00-<chapter-name>.md`: chapter introduction, stating what the chapter solves
- `NN-MM-<name>.md`: a note within chapter `NN`

## Conventions

- Folder and file names are lowercase and hyphen-separated.
- When adding or extending notes, put them in the matching chapter (or create a file following the numbering above) and update that handbook's `SUMMARY.md`.
- When adding a new handbook, also add a line for it to `INDEX.md`.

## Writing style

- Prioritize English terms, followed by Vietnamese translations in parentheses. For example: `Pointer (con trỏ)`.
- Whenever new content is written, any English term appearing for the first time within a given handbook must be accompanied by an explanation and recorded in a `terms-translation` file specific to that handbook.
- Once an English term has been explained, no further explanation is required for subsequent occurrences.

## Sources

- When citing a source, the link text must contain only the source name, for example `[The Rust Book](https://doc.rust-lang.org/book/)`. Do not add chapter titles, section names, or other text inside the square brackets, and leave the URL unchanged.

## Git

- Do not run any of these Git commands: `git commit`, `git push`, `git reset`, `git checkout`, `git restore`, `git clean`.
