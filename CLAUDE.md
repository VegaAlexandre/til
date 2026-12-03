# til

Public collection of short "Today I Learned" notes. Readers are developers who arrive from a search or from the GitHub profile, so each note must make sense on its own.

## Hard rules

- **Everything here is public.** Never include employer or client information, internal system names, personal data, credentials or local file paths. Examples use invented data.
- **English only**, including file names and commit messages.
- **Plain GitHub Markdown.** No frontmatter, no Obsidian `[[wikilinks]]` and no draft instructions left in the text.

## Structure

| Path | Purpose |
| --- | --- |
| `README.md` | Index of all notes, grouped by topic. |
| `<topic>/<short-title>.md` | One note per file. Lowercase, words separated by hyphens. |
| `_templates/til.md` | Starting point for a new note. |

Create a topic folder only when its first note is ready.

## Writing a note

- Cover one idea. If a note needs two titles, split it.
- Write the title as a statement of what was learned, not as a topic name.
- Keep the template sections: TL;DR, Example, Why it matters, Source.
- Run every example before publishing. Paste the real output and state the versions used.
- Explain in your own words and link to the source. Do not copy passages from documentation.

## Adding a note

1. Copy `_templates/til.md` to `<topic>/<short-title>.md` and write the note.
2. Run the examples.
3. Add a link under the topic in `README.md`, using the note's title as the link text.
4. Commit the note and the index together.

When a note is renamed or removed, update `README.md` in the same commit.

## Commit messages

Format: `<type>(<optional scope>): <subject>`. Imperative mood, lowercase, no trailing period, first line up to 72 characters. The main branch is `master`.

| Type | Use for |
| --- | --- |
| `docs` | Adding or improving notes, the README or this file. Default type. |
| `fix` | Correcting a wrong statement or a broken example. |
| `style` | Formatting only. |
| `chore` | Housekeeping, such as `.gitignore` or templates. |
| `ci` | Automation, such as link checks. |
| `remove` | Deleting an outdated note. |
| `revert` | Reverting a previous commit (cite the hash in the body). |

Example: `docs(python): add note on type hints at runtime`.
