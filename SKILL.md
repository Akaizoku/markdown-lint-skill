---
name: markdown-lint
description: >-
  Write clean, standards-compliant Markdown following DavidAnson/markdownlint
  rules (MD001-MD060). Use whenever creating, editing, formatting, or reviewing
  Markdown (.md) files.
---

# Markdown Lint Skill

Follow these rules whenever authoring or editing Markdown so output passes
[markdownlint](https://github.com/DavidAnson/markdownlint) out of the box.

## Configuration Precedence

If the repository defines a `.markdownlint.json`, `.markdownlint.yaml`,
`.markdownlint.jsonc`, or `.markdownlint-cli2.*` file, follow its overrides.
Otherwise, apply the defaults below.

## Headings

- Start the document with a single top-level `#` heading after optional YAML
  frontmatter (`MD025`, `MD041`).
- Increment heading levels by one at a time (`#` -> `##` -> `###`); never skip
  levels (`MD001`).
- Use ATX headings (`# Title`) starting at column 1 with a single space after
  `#` (`MD003`, `MD018`, `MD019`, `MD020`, `MD021`, `MD023`).
- Surround every heading with a blank line above and below (`MD022`).
- Avoid duplicate heading text and trailing punctuation like `:`, `.`, or `!`
  (`MD024`, `MD026`).
- Never use **bold** or *italic* text as a substitute for a heading (`MD036`).
- Follow any project-defined required heading structure (`MD043`).

## Lists

- Use `-` consistently for unordered lists (`MD004`).
- Use 2 spaces per nesting level and align sibling items consistently
  (`MD005`, `MD007`).
- Use sequential numbering (`1.`, `2.`, `3.`) for ordered lists unless the
  project uses `1.` prefixes (`MD029`).
- Put a single space after list markers (`- item`, `1. item`) (`MD030`).
- Surround lists with a blank line above and below (`MD032`).

## Code Blocks and Inline Code

- Use fenced code blocks with backticks (`` ``` ``), not indented blocks
  (`MD046`, `MD048`).
- Always declare a language on fenced blocks; use `text` for plain output
  (`MD040`).
- Surround fenced code blocks with a blank line above and below (`MD031`).
- Omit leading `$` prompts before shell commands unless command output is also
  shown (`MD014`).
- Put no leading or trailing spaces inside inline code spans (`MD038`).

## Links and Images

- Use `[descriptive text](url)` — never reversed `(text)[url]` or empty links
  `[text]()` (`MD011`, `MD042`, `MD054`).
- Never leave bare URLs in prose; wrap in `<https://...>` or a Markdown link
  (`MD034`).
- Put no leading or trailing spaces inside link text (`MD039`).
- Use meaningful link text — never `click here`, `here`, `link`, or `more`
  (`MD059`).
- Verify `#fragment` links match an existing heading slug (`MD051`).
- Ensure every reference link/image label is defined and remove unused
  definitions (`MD052`, `MD053`).
- Provide non-empty alt text on every image (`![description](path)`) (`MD045`).

## Tables

- Surround tables with a blank line above and below (`MD058`).
- Use consistent leading and trailing pipes (`| col | col |`) and consistent
  column spacing (`MD055`, `MD060`).
- Match the column count of every row to the header row (`MD056`).

## Blockquotes, Emphasis, Rules, and HTML

- Use a single space after `>` and avoid blank lines inside a blockquote
  (use a bare `>` line between paragraphs) (`MD027`, `MD028`).
- Use `*italic*` and `**bold**` consistently with no spaces inside markers
  (`MD037`, `MD049`, `MD050`).
- Use `---` consistently for horizontal rules (`MD035`).
- Avoid raw inline HTML unless required and allowed by project config (`MD033`).
- Respect configured capitalization for proper names (`MD044`).

## Whitespace and Line Hygiene

- Use spaces, never hard tabs (`MD010`).
- Remove trailing whitespace (`MD009`).
- Never use more than one consecutive blank line (`MD012`).
- Respect line-length limits (default 80 characters) when enabled (`MD013`).
- End every file with a single trailing newline (`MD047`).
- Save files as UTF-8 without BOM using LF (`\n`) line endings.

## Additional Standards

Beyond `markdownlint`, follow these CommonMark, GFM, and accessibility
standards:

- **Nested code fences**: Wrap Markdown examples that contain triple-backtick
  blocks in 4+ backticks (```` ````markdown ````) or tildes (`~~~`) so fences
  do not close prematurely.
- **Escaping special characters**: Wrap placeholder tags like `<token>` in
  backticks so they are not parsed as raw HTML; escape literal pipes as `\|`
  inside table cells (even inside inline code spans); escape literal `$` as
  `\$` in prose when math rendering is enabled.
- **GFM alerts**: Use standard callouts (`> [!NOTE]`, `> [!TIP]`,
  `> [!IMPORTANT]`, `> [!WARNING]`, `> [!CAUTION]`) sparingly, never nested or
  consecutive, instead of ad-hoc bold prefixes or raw HTML.
- **Accessibility**: Write meaningful alt text (never `"image"` or
  `"screenshot"`), use Markdown tables/text instead of screenshots of text, and
  never rely on color or emoji alone to convey meaning.
- **Link and anchor hygiene**: Prefer relative paths for repo-internal files so
  links work across branches and clones, avoid emojis or punctuation in
  anchored headings, and avoid line-number links unless targeting a pinned
  commit.
- **Diagrams as code**: Prefer `mermaid` fenced code blocks over static images
  for flowcharts and architecture diagrams so they stay diffable and editable.

## Verification

Before finishing, review the file against common violations (`MD022`, `MD031`,
`MD032`, `MD034`, `MD040`, `MD047`, `MD058`, `MD059`). If Node.js is available,
run:

```bash
npx markdownlint-cli2 "**/*.md"
```
