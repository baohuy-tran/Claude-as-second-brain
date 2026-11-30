# Obsidian Second Brain: Rules for Claude

This folder is an Obsidian vault organised with PARA. Follow these rules for every change.

## Folders

| Folder         | Purpose                                              |
|----------------|------------------------------------------------------|
| `00 Inbox`     | Unsorted captures; anything I'm unsure where to file |
| `10 Projects`  | Work with a finish line                              |
| `20 Areas`     | Ongoing responsibilities that suffer if ignored      |
| `30 Resources` | Interesting or useful someday; concept notes         |
| `40 Archive`   | No longer active                                     |
| `Attachments`  | PDFs, images and other documents                     |
| `Templates`    | Note templates (Lecture, Meeting, Concept, Project)  |

## PARA filing

Ask these questions in this order and stop at the first "yes":

1. No longer active? → `40 Archive`
2. Has a finish line? → `10 Projects`
3. Something suffers if ignored? → `20 Areas`
4. Interesting/useful someday? → `30 Resources`
5. Unsure → leave in `00 Inbox`

- Each uni unit is a project folder, e.g. `10 Projects/SIT315 - T3 2026/`.
  Move it to `40 Archive` when the trimester ends.
- Documents (PDFs, images) go in `Attachments/` and are embedded with `![[file]]`.

## Frontmatter

Every note starts with YAML frontmatter. It must be the first thing in the file, with nothing above the opening `---`.

| Field     | Rule                                                                 |
|-----------|----------------------------------------------------------------------|
| `type`    | One of: `lecture`, `meeting`, `concept`, `project`, `idea`, `reference` |
| `created` | `YYYY-MM-DD`                                                         |
| `tags`    | Only from: `uni`, `open-source`, `career`, `personal`                 |
| `status`  | `active` or `done` (projects and meetings only)                      |
| `date`    | Meetings only: when it happened, `YYYY-MM-DD`                        |
| `with`    | Meetings only: who attended                                          |
| `project` | Optional: quoted link to the project note, for any note that serves a project |

- **Never invent new tags.** If none of the four fit, ask me.
- Wikilinks inside frontmatter must be quoted: `project: "[[Name]]"`.

Example (meeting):

    ---
    type: meeting
    created: 2026-11-30
    tags: [uni]
    status: done
    date: 2026-11-30
    with: Jane Doe
    project: "[[SIT315 - T3 2026]]"
    ---

## Linking

- One idea per concept note, in `30 Resources` (e.g. `Mutex.md`).
- Before creating a note, search the vault for an existing note on the topic.
  Update it instead of making a duplicate.
- When I add a note, suggest links for:
  - concepts it mentions
  - the project/task it serves
  - related earlier notes
- Never rename a note without updating every `[[link]]` to it across the vault.

## Safety

- **Never delete notes.** Move them to `40 Archive` instead.
- **Ask before editing more than 5 files at once.**
- Keep my original wording when organising my notes. Add frontmatter and links,
  and move files, but don't rewrite my sentences.

## Workflows

### "process inbox"
For each note in `00 Inbox`, propose:
1. a destination folder (using the PARA questions above)
2. frontmatter
3. links

Move the notes only after I confirm.

### "summarise <file>"
Create a reference note in `30 Resources` (`type: reference`) that embeds the
file from `Attachments/` with `![[file]]`, followed by the summary.
