# Atlas demo vault — agent guidance

This is a small, densely linked demo vault for the Atlas knowledge base app.
It exists to show what Atlas looks like populated with real, interconnected
content. Conventions follow the Atlas brief.

## Structure

- `notes/` — all content notes (people, projects, quarters, areas, topics,
  meetings, plain notes).
- `type/` — type definitions. Each is a note whose title is the type name and
  whose system properties describe display: `_icon` (a Lucide icon),
  `_color` (a palette name), `_plural` (the sidebar group label).
- `views/` — saved views (YAML): filter + sort definitions.
- `config/` — `relations.yml` (exclude prose fields from relationship
  detection) and `semantic-properties.yml` (declared property types).
- `attachments/` — pasted/dropped files.

## Frontmatter conventions

- `type:` — the kind of note (person, project, quarter, area, topic, meeting,
  note). Matched case-insensitively against the `type/` definitions.
- `status:` — workflow state (active, done, planned).
- Relationships are frontmatter fields whose values are `[[wikilinks]]` —
  detected dynamically, not by a fixed field list. The ones used here:
  `belongs_to`, `related_to`, `has`, `owner`, `aliases`.
- `start_date:` / `end_date:` / `date:` — time bounds.

## Wikilinks

`[[Target]]` resolves by title (filename, or a `title:`/`aliases:` override),
case-insensitively. Links appear in both frontmatter values and body prose.

## The link graph

Two clusters plus a topic hub:

- **Planning:** quarters `has` projects; projects `belongs_to` a quarter and
  have an `owner` person.
- **Ownership:** areas `has` projects and are owned by a person; people
  `related_to` their areas.
- **Topics:** topic notes link down to the notes that explore them; notes link
  back via `related_to`.

Open any project (e.g. Atlas Editor) and toggle Neighborhood to see the graph.
