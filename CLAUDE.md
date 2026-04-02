# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

Kepano's personal Obsidian vault template — a bottom-up note-taking system for organizing interests. Not a software project. See https://stephango.com/vault for the full philosophy.

## Vault structure

| Directory | Purpose |
|-----------|---------|
| `Templates/` | 88+ markdown templates with YAML frontmatter for consistent note creation |
| `Templates/Bases/` | 29 `.base` files — Obsidian's database-like views with filters, sorting, and multiple views |
| `Categories/` | 21 hub pages (Movies.md, Books.md, etc.) that embed Base views |
| `Daily/` | Daily notes, auto-created from Daily Note Template |
| `Notes/` | Evergreen/concept notes |
| `Clippings/` | Web clippings and saved passages |
| `References/` | People, places, topics |
| `Attachments/` | Images and media files |

## Key patterns

**Template → Note → Category → Base pipeline**: Templates define frontmatter schema. Notes are created from templates. Category pages embed `.base` views. Bases query notes by `categories` property and display them as filtered/sorted tables.

**Linking convention**: Notes reference their category via the `categories` frontmatter property using wiki-link syntax: `categories: ["[[Movies]]"]`. Bases filter on this (e.g., `categories.contains(link("Movies"))`).

**Base embedding**: Category pages embed base views with section targeting: `![[Movies.base#Favorites]]`.

**Date-based notes**: Daily notes go to `Daily/` folder using Daily Note Template. Journal entries use zk-prefixer format `YYYY-MM-DD HHmm` and go to root `/`.

## Property type system

Custom property types are defined in `.obsidian/types.json`. Key conventions:
- `rating` (number), `year` (number), `pages` (number), `runtime` (number), `price` (number)
- `author`, `genre`, `categories`, `director`, `cast`, `ingredients`, `topics` (multitext — arrays)
- `created`, `date`, `last`, `published`, `start`, `end`, `birthday`, `acquired` (date)
- `source`, `model`, `address`, `imdbId`, `twitter`, `phone` (text — single value)

## Base file format

`.base` files use a YAML-like DSL:
```yaml
filters:
  and:
    - categories.contains(link("Movies"))
    - '!file.name.contains("Template")'
properties:
  file.name:
    displayName: Name
  note.rating:
    displayName: Rating
views:
  - type: table
    name: All
    order: [file.name, year, director, rating]
    sort:
      - property: director
```

Properties use `note.*` prefix for frontmatter fields and `file.*` for file metadata.

## Obsidian Markdown syntax

This vault uses Obsidian Flavored Markdown (extends CommonMark/GFM):

```markdown
[[Note Name]]                          Wikilink
[[Note Name|Display Text]]             Wikilink with alias
[[Note Name#Heading]]                  Link to heading
[[Note Name#^block-id]]                Link to block
![[Note Name]]                         Embed full note
![[Note Name#Heading]]                 Embed section
![[image.png|300]]                     Embed image with width
![[file.base#View Name]]              Embed specific base view
==Highlighted text==                   Highlight
%%Hidden comment%%                     Comment (hidden in reading view)
#tag #nested/tag                       Inline tags
```

Callouts:
```markdown
> [!note] Title
> Content here.

> [!warning]- Collapsed by default
> Foldable callout.
```

Types: `note`, `tip`, `warning`, `info`, `example`, `quote`, `bug`, `danger`, `success`, `failure`, `question`, `abstract`, `todo`.

## Obsidian Bases syntax

`.base` files are YAML defining database views over vault notes.

**Filter functions:**
- `file.hasTag("tag")` — note has tag
- `file.inFolder("Folder")` — note is in folder
- `file.hasLink("Note")` — note links to another note
- `categories.contains(link("Movies"))` — multitext property contains link
- Operators: `==`, `!=`, `>`, `<`, `>=`, `<=`, `&&`, `||`, `!`

**Property namespaces:**
- `note.*` or bare name — frontmatter properties (e.g., `note.rating` or `rating`)
- `file.*` — file metadata (`file.name`, `file.path`, `file.ctime`, `file.mtime`, `file.size`, `file.tags`, `file.links`, `file.backlinks`)
- `formula.*` — computed values defined in `formulas:` section

**Formulas:**
```yaml
formulas:
  days_old: '(now() - file.ctime).days'
  status_icon: 'if(done, "✅", "⏳")'
  formatted: 'if(price, price.toFixed(2) + " USD")'
```

Key functions: `date()`, `now()`, `today()`, `if(cond, true, false)`, `link()`, `file()`, `duration()`. Date subtraction returns Duration — access `.days`, `.hours` etc. before using number methods.

**Views:** `table`, `cards`, `list`, `map`. Each view can have its own `filters`, `order`, `sort`, `groupBy`, `limit`, and `summaries`.

**Summaries:** `Average`, `Sum`, `Min`, `Max`, `Median`, `Range`, `Earliest`, `Latest`, `Checked`, `Unchecked`, `Empty`, `Filled`, `Unique`.

**YAML quoting:** Use single quotes for formulas containing double quotes: `'if(done, "Yes", "No")'`. Always guard nullable properties: `'if(due, (date(due) - today()).days, "")'`.

## When editing this vault

- Every note template must include a `categories` property linking to its parent category page
- Maintain consistent frontmatter schemas — check the existing template for that type before creating notes
- Base filters always exclude templates: `!file.name.contains("Template")`
- Attachments go in `Attachments/`, not inline with notes
- Use `[[wikilinks]]` for internal links, not markdown links
